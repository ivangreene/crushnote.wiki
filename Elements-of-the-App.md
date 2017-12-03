## Necessary:
#### User Management
  - [X] creation
  - [X] login
  - [X] logout
  - [ ] delete
#### Game Management
 - [X] room creation
    - done server side, still need to do client side
 - [X] room joining
    - use `api/games` route to see list of all games, see wiki: Game state API calls
    - done server side, still need to do client side
 - [ ] start game
 - [ ] room leaving?
    - done server side, still need to do client side
 - [ ] room closing (when game ends)
    - when game ends, emit socket disconnection
#### Game Play
 * Server logic to send correct information to correct players during play: use maps/hashes of userId and session
 * Card information (name, text, number) stored server side - sent client side during play
#### UI
 * Landing page
 * Lobby page
    - when a player creates a new game, alert/warn them that **only** they can start a game
 * Game page (two player, three player, four player layouts)

## Optional:
#### Tests