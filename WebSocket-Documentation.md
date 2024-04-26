
## CivClone Websocket Protocol
The server and clients communicate over a WebSocket connection. When a new connection is made, the following handshake must be completed:

#### Handshake
- Server sends `state_version`
- Client responds with `<client_id>,<major>,<minor>,<patch>` (for example, version `0.2.1` of the web client may respond with `html,0,2,1`)
- Server sends `max_packet_size`
- Client responds with the max packet size it is able to receive in bytes. If the given max size is less than `0`, no size limit will be set and the server will always send messages in a single packet no matter their size.
- Server sends `handshake_complete`, signalling to the client that it has sucessfully connected.

#### Message Protocol
After the handshake has been completed, the server and client will communicate according to the following protocol:

The client may send messages to the server at any time. The server will process any commands in the order they were received, but does not guarantee any responses will be sent in the same order. Processing a response to a message should never depend on knowing the contents of the original message, any information required should be sent with the response.

Messages from the client to the server should be JSON blobs in the following format:
```json
{
  "actions": [<list of actions>]
}
```
The `actions` list may contain any of the [Actions](#actions) listed below. Several actions may be sent in the same message
```json
{
  "actions": [
    [<action>, [<argument>]],
    [<action2>, []],
    [<action3>, [<arg1>, <arg2>, <etc.>]]
  ]
}
```
The actions will be executed in the same order they were listed.

Messages from the server to the client will also be JSON blobs in the following format:
```json
{
  "update": [<list of updates>],
  "error": [<list of errors>]
}
```
Neither `update` nor `error` is guaranteed to be present in the JSON blob, but at least one will generally exist, and nothing prevents both from existing. The `update` list may contain any of the [Updates](#updates) listed below, and the `error` list may contain any of the [Errors](#errors).

#### Message Chunking
If a max packet size has been set and a message exceeds this size limit, the server will split the message up into chunks. To indicate this the server will first send `@packet_size,<chunks>`. The client must respond with `@received_chunk` to this message, as well as to the next `<chunks>` messages. The server will not send the next chunk until it receives the `@received_chunk` message. After all chunks have been sent and confirmed to be received, the server will resume sending messages as normal.

### Actions
Commands sent from the client to the server to interact with the game.

#### listMethods
TODO rename this to `listActions`
Responds with a list of all valid actions for this server.
```ts
["listMethods", []]
```
#### setPlayer
Sets the username for the current connection. Responds with a `currentUser` update if successful.
```ts
["setPlayer", [username: string]]
```
#### verifyPlayer
Responds with a `currentUser` update if sender has set their username.
```ts
["verifyPlayer", []]
```
#### exportGame
Responds with a `gameExportData` update if sender is currenly in a game.
```ts
["exportGame", []]
```
#### createGame
Tries to create a new game using the provided settings. Responds with `serverError` error if unsuccessful.
```ts
[
  "joinGame",
  [
    playerCount: number,
    mapOptions: {
      width: number,
      height: number,
    },
    options: {
      seed: number | null,
      gameName: string | undefined,
    },
  ]
]
```
#### joinGame
Tries to add the current connection to the game with ID `gameID`. Responds with [leaderID](#leaderid) and [civPool](#civpool) updates if successful; with [kicked](#kicked) error if unsuccessful. A [leaderData](#leaderdata) update will also be sent to all conntected players if successful, including the sender. A [gameList](#gamelist) update will also be sent to all users who are *not* currently connected to a game.
```ts
["joinGame", [gameID: number]]
```
#### getGames
Responds with a [gameList](#gamelist) update.
```ts
["getGames", []]
```
#### selectCiv
Sets the leader of the civilization controlled by the current connection to `leaderID`. Responds with [civPool](#civpool) update if successful; with [civTaken](#civtaken) error if unsuccessful.
```ts
["setLeader", [leaderID: number]]
```
#### ready
Indicate whether or not the sender is ready to begin the game. If the sender has nnot selected a civilization (using the [selectCiv](#selectciv) action), a [notReady](#notready) error will be sent.
```ts
["ready", [state: boolean]]
```
#### turnFinished
Indicate whether or not the sender has finished their turn. When all active players are finished, their turns are ended and the server sends a [endTurn](#endturn) update. If this action is sent after the sender's turn has ended and before the next turn has begun, the server will reply with a [turnExpired](#turnexpired) error.
```ts
["turnFinished", [state: boolean]]
```
#### attack
Use the unit at `srcCoords` to attack the unit at `targetCoords`, without attempting to move. If the unit at `srcCoords` does not exist or is not controlled by the sender, the command will be ignored. Otherwise, the attack will be atttempted. Whether or not it was successful, the server will reply with a [unitPositionUpdate](#unitpositionupdate) update.
```ts
["attack", [srcCoords: Coords, targetCoords: Coords]]
```
#### moveUnit
Moves unit at `srcCoords` along `path`. Returns early if a move is invalid. If `attack` is true, perform an attack if the move would cause the unit to overlap an enemy unit. The server will reply with a [unitPositionUpdate](#unitpositionupdate) update.
```ts
["moveUnit", [srcCoords: Coords, path: Coords[], attack: boolean]]
```
#### settleCity
Settles a city at `coords` with the name `name`. If the city cannot be settled, a [displayError](#displayerror) error will be sent to tell the sender why.
```ts
["settleCity", [coords: Coords, name: string]]
```
#### getImprovementCatalog
If the sender controls the tile at `coords`, the tile can be built on, and the tile contains one of the sender's builders, the server will respond with a [improvementCatalog](#improvementcatalog) update containing all the improvements that builder can build and the cost of building them.
```ts
["getImprovementCatalog", [coords: Coords]]
```

### Updates
Updates sent from the server to the client.

#### gameList
List of all available games.
```ts
[
  "gameList",
  [
    gameList: {
      [gameID: string]: {
        gameName: string,
        playerCount: number,
        playersConnected: number,
      },
    },
  ]
]
```
#### beginGame
Indicates that our game has started, and provides the width and height of the map as well as the player count of the game.
```ts
["beginGame", [[width: number, height: number], playerCount: number]]
```
#### beginTurn
Indicates that our turn has begun.
```ts
["beginTurn", []]
```
#### setMap
Update our map. `tiles` is an array `map.width * map.height` long, consisting of either Tile objects, or null if that tile has not been discovered by us.
```ts
[
  "setMap",
  [
    tiles: ({
      type: string;
      elevation: number;
      knowledges: {
        [name: string]: number,
      },
      improvement: Improvement;
      movementCost: MovementCost;
      unit: Unit;
      yield: Yield,
      owner?: City;
      visible: boolean;
      walls: Wall[];
    } | null)[],
  ]
]
```
#### civData
```ts
{
  update: [
    [civData, [civData: { [civID: number]: CivilizationData }]]
  ]
}
```
#### civID
```ts
{
  update: [
    [civID, [civID: number]]
  ]
}
```
#### colorPool
DEPRECATED: Use `leaderPool`.
```ts
{
  update: [
    [colorPool, []]
  ]
}
```
#### endTurn
Sent to all active players when the turn ends.
```ts
{
  update: [
    [endTurn, []]
  ]
}
```
#### gameExportData
All game data as a JSON string.
```ts
{
  update: [
    [gameExportData, [data: JSON]]
  ]
}
```
#### leaderPool
```ts
{
  update: [
    [leaderPool, [leaders: Leader[], takenLeaders: Leader[], players: {[playerName: string]: PlayerData}]]
  ]
}
```
#### tileUpdate
```ts
{
  update: [
    [tileUpdate, [coords: Coords, tile: TileData | null]]
  ]
}
```

### Errors


#### colorTaken
DEPRECATED: Use leaderTaken
```ts
{
  error: [
    [colorTaken, []]
  ]
}
```
#### kicked
```ts
{
  error: [
    [kicked, [reason: string]]
  ]
}
```
#### leaderTaken
```ts
{
  error: [
    [leaderTaken, [reason: string]]
  ]
}
```
#### notReady
```ts
{
  error: [
    [notReady, [reason: string]]
  ]
}
```
#### turnExpired
Returned if an action is sent out-of-turn. In other words, if it was sent after an [endTurn](#endturn) update was sent but before the next [beginTurn](#beginturn) update has been sent.
```ts
["turnExpired", []]
```

### Types
Due to how often we use them, a few custom types have been left in this document:
```ts
type Coords = {
  x: number,
  y: number,
};

type DomainID = {
  subID: number,
  type: DomainType,
};
```