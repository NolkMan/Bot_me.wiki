## Commands
- [`adduser <uname> <passwd>`](#adduser)
- [`showgames`](#showgames)
- [`showclients`](#showclients)
- [`setgame <gid>`](#setgame)
- [`dropclient <cid>`](#dropclient)

## How to use
The program will actively read the in stream, so if program is run in console all the commands here should be written there

--------------

## Commands

### `adduser`
usage: `adduser <uname> <passwd> ` \
Adds user with with username 'uname' and password 'passwd' to the database of current users that can connect to the server

### `showgames`
usage: `showgames` \
Will show all games that are currently running in a format:

`<game name>:<gid>:<port>`

### `showclients`
usage: `showclients` \
Will show all clients connected to the current game in a format:

`<cid>:<pid>:<uname>:<is_registered>`

### `setgame`
usage: `setgame <gid>` \
Will use given gid for next commands that require specific game to function

### `dropclient`
usage: `dropclient <cid>` \
Will disconnect client with given cid from currently set game