# Events from client to server :

## All events
- `create game`
- `join game`
- `leave game`
- `list game`
- `message`

## Events
### `create game`
- **description:**
- **parameters:**
  - `name` (`string`)
  - `maxPlayers` (`integer`)
  - `password` (`string`) [optional]
- **possible response:**
  - `game created`:

***

### `join game`
- **description:**
- **parameters:**
  - `gameId` (`integer`)
- **possible response:**
  - `new player`:
  - `refused`:
  - `error`:

***

### `leave game`
- **description:**
- **parameters:** *(no parameters)*
- **possible response:**
  - `game left`:
  - `error`:

***

### `list games`
- **description:**
- **parameters:** *(no parameters)*
- **possible response:**
  - `list games`:

***

### `message`
- **description:**
- **parameters:**
  - `message` (`integer`)
- **possible response:**
  - `message`: