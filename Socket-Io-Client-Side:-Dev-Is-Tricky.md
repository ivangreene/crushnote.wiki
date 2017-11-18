The React development environment runs two servers concurrently, which upsets socket.io. This code checks whether the environment is `production` or not and then uses the correct source code to output the correct src path for the socket.io js file.

```isProduction() {
    return process.env.NODE_ENV === 'production';
  }

  componentWillMount() {
    const script = document.createElement("script");
    script.src = (this.isProduction() ? '/' : 'http://localhost:3001/')
      + 'socket.io/socket.io.js';
    // This loads asynchronously for some reason.
    document.body.appendChild(script);
  }```