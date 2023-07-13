
### Actions
#### endTurn
DEPRECATED: Use `turnFinished` action instead.

```ts
{
  actions: [
    [endTurn, []]
  ]
}
```
#### exportGame
Responds with a `gameExportData` update if sender is currenly in a game.

```ts
{
  actions: [
    [exportGame, []]
  ]
}

```
#### getGames
Responds with a `gameList` update.

```ts
{
  actions: [
    [getGames, []]
  ]
}

```
#### joinGame
Tries to add the current connection to the game with ID `gameID`. Responds with `civID` and `colorPool` updates if successful; with `kicked` error if unsuccessful.

```ts
{
  actions: [
    [joinGame, [gameID: number]]
  ]
}

```
#### moveUnit
Moves unit at `src` along `path`. Returns early if a move is invalid.

```ts
{
  actions: [
    [moveUnit, [src: Coords, path: Coords[], actions: boolean]]
  ]
}
```
#### ready
```ts
{
  actions: [
    [ready, [state: boolean]]
  ]
}

```
#### setColor
DEPRECATED: Use `setLeader`.

```ts
{
  actions: [
    [setColor, [color: string]]
  ]
}

```
#### setLeader
Sets the leader of the civilization controlled by the current connection to `leaderID`. Responds with `leaderPool` update if successful; with `leaderTaken` error if unsuccessful.

```ts
{
  actions: [
    [setLeader, [leaderID: number]]
  ]
}

```
#### setPlayer
Sets the username for the current connection.

```ts
{
  actions: [
    [setPlayer, [username: string]]
  ]
}
```
#### settleCity
Settles a city at `coords` with the name `name`.

```ts
{
  actions: [
    [settleCity, [coords: Coords, name: string]]
  ]
}
```
#### turnFinished
Flags an active player as "finished"; "unfinished" if state = false. When all active players are finished, their turns are ended.

```ts
{
  actions: [
    [turnFinished, [state: boolean]]
  ]
}
```
### Updates
#### beginGame
`width` and `height` of map; `playerCount` of game.

```ts
{
  update: [
    [beginGame, [[width: number, height: number], playerCount: number]]
  ]
}

```
#### beginTurn
```ts
{
  update: [
    [beginTurn, []]
  ]
}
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
#### gameList
List of all available games.

```ts
{
  update: [
    [gameList, [gameIDs: number[]]]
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
#### setMap
```ts
{
  update: [
    [setMap, [tiles: (TileData | null)[]]]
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
Returned if an action is sent out-of-turn.

```ts
{
  error: [
    [turnExpired, []]
  ]
}
```