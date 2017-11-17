### Testing
Testing works for both server side unit tests and react component tests - also tested server side, but using a dom model to simulate a browser.

Commands are:
  - `yarn test`, run tests once
  - `yarn test:watch` run tests continuously
  - `yarn dev` runs server and includes testing every time a file is saved.

### Database Interactions
While developing it is useful to automate some database interaction to avoid repeating common commands by hand.
Commands are:
  - `yarn seed` which seeds a database with sample user and game information.

The app accesses database information using environment variables, so make sure your .env file has a line like the following:
LOCAL_MONGO_DB = yourDbNameHere