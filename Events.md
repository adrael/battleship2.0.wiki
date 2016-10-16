# List of events:

## Quick intro:

To send an event to the server, the client needs to connect with it via socket.io:  

    var client = io(9001);
    client.emit('list games');
    client.emit('message', "Hello there!");

To receive a particular event from the server:

    client.on('nickname', function (nickname) {
        // your code…
    });

## All events

From **client** to **server**
- `create game`
- `join game`
- `leave game`
- `list game`
- `message`

From **server** to **client**  
***TODO***

## Events from client to server:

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

## Events from server to client:  
***TODO***