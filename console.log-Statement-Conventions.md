In order not to create a jumble of `console.log`s with no clear origin, log statements should be prepended with a color coded name of the originating piece of the application. Dividing into categories like express, Mongoose, socket.io, etc.

You can color these with `chalk` like so:
```js
const chalk = require('chalk');

// Something express related:
console.log(`${chalk.underline.white('express')}: Server listening at...`);
```

Current colors:
- `express`: `chalk.underline.white('express')`
- `Mongoose`: `chalk.underline.yellow('Mongoose')`
- `socket.io`: `chalk.underline.green('socket.io')`