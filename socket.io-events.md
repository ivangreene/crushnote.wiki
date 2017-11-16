#### Server -> Client

- `gameStateUpdate`: sends a partial update to the current game state (could be integrated into the existing state on the client using Object.assign?)

- `gameError`: communicates an error, such as an invalid move

- `openGame`: communicates that a game is available to be joined

#### Client -> Server

- `gameMove`: sends a description of the player's move. Uses the cookie stored with the client to determine the originating player is part of the specified game.

- `newGame`: tells the server to set up a new game and advertise it to other players

- `searchingForGame`: tells the server this client is searching for a game to join, subscribing them to events about new games ('openGame')

- `joinGame`: tells the server to add this user to the game identified by gameID

- `spectateGame`: tells the server to subscribe this user to public events of the game identified by gameID

socket.io has a concept of "rooms" that can be used for separating individual games so that we aren't needlessly broadcasting each game event to every client. We can also use this to create a room called "searching" or something that would broadcast a list of games that are available to be joined before they begin.