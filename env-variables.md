Environment variables used throughout the project. Code is configured to read from the `.env` file automatically, or you can use regular environment variables of course.
- `COOKIE_SECRET` - used for session related cookies. Easy to generate and append a secret on macOS with this one-liner: `echo COOKIE_SECRET=$(uuidgen) >> .env`
- `MONGODB_URI` - full URI for accessing your MongoDB instance. Passed to Mongoose connect.
- `LOCAL_MONGO_DB` - you can use this if you haven't set the previous variable. It should just be the name of a database to access on `localhost` with no credentials.

Sample `.env` file:
```bash
COOKIE_SECRET=foobar # doesn't matter so much for local testing
LOCAL_MONGO_DB=crushnote-test-1 # will connect to mongodb://localhost/crushnote-test-1
```