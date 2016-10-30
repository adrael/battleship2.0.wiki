# Events from client to server :

## All events
- `create game`
- `join game`
- `leave game`
- `list games`
- `ready`
- `place ships`
- `play turn`
- `message`

## Events
### `create game`
- **description:** Used when the client wants to create a new game. If the client is already in a game, the creation will be denied.
- **parameters:**
  - `name` (`string`) the name of the game
  - `maxPlayers` (`integer`) the number max of player
  - `password` (`string`) [optional] if indicated, the game will be password protected
- **possible response:**
  - `game created`: Once the server successfully create the room.
  - `error`: When the player is already in a room.

***

### `join game`
- **description:** Used when the client wants to join a game.
- **parameters:**
  - `gameId` (`integer`) The id of the game the client wants to join in. The game id can be found with the request `game lists`.
- **possible response:**
  - `new player`: The client successfully join the game.
  - `refused`: The game refused the client.
  - `error`: The parameter `gameId` was missing from the request.

***

### `leave game`
- **description:** Used when the client wants to leave the game it's currently in.
- **parameters:** *(no parameters)*
- **possible response:**
  - `game left`: Other clients from the game will be notified a client has left.
  - `error`: The client was not in any game.

***

### `list games`
- **description:** Used when the client wants to have the list of all the available game
- **parameters:** *(no parameters)* `TODO`: add filters (no password/name/nbr of players…)
- **possible response:**
  - `list games`: The full list of games currently waiting for players.

***

### `ready`
- **description:** Used when the game started. Set the status of the player, when all the players are ready, the game starts.
- **example:**
    `socket.emit('ready', true);`
- **parameters:**
  - `ready:` (boolean) The state of the player
- **possible response:**
  - `player ready`: All players in a game are notified on a player's state.

***

### `place ships`
- **description:** Used when the player wants to set is ships.
- **example:**  
    `var ships = [ship1, ship2, …];`  
    `socket.emit('place ships', ships);`
- **parameters:**
  - `ships [List of ship]:` The configuration the player choose to play. A `ship` is an Object with the following parameters:
    - `x:` (`integer`) the position X of the ship
    - `y:` (`integer`) the position Y of the ship
    - `width:` (`integer`) the dimension of the ship in the X axis
    - `height:` (`integer`) the dimension of the ship in the Y axis
    - `type:` (`string`) the type of the ship (`destroyer`, `carrier`, `battleship`, `submarine`, `cruiser`)
- **possible response:**
  - `ship placement`: Response of the server, if the answer is `true`, the configuration is valid, otherwise, a message is provided.
  - `error` if the player tries to place the ships when the game state is not `SETTING`

***

### `play turn`
- **description:** Used when the player wants to play is actions.
- **example:**  
    `var actions = [action1, action2, …];`  
    `socket.emit('play turn', actions);`
- **parameters:**
  - `actions [List of actions]:` The actions the player choose to play for the current turn. An `action` is an Object with the following parameters:
    - `x:` (`integer`) the position X of the action
    - `y:` (`integer`) the position Y of the action
    - `type:` (`string`) the type of the action (only `bomb` for the moment)
- **possible response:**
  - `ship placement`: Response of the server, if the answer is `true`, the player's actions are valid, otherwise, a message is provided.
  - `error` if the player tries to play when the game state is not `PLAYING`

***

### `message`
- **description:** Used when the player wants to send a message. If the player is "in-game", the message will be send to all the player present in the game. If the player is not in a game, the message will be send to all player present in the "lobby".
- **parameters:**
  - `message` (`integer`)
- **possible response:**
  - `message`: