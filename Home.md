# Getting started

To start with bancho.js

Install all the dependencies you need

```sh-session
npm install @tawan475/bancho.js dotenv
```

Require dependencies
```js
require('dotenv').config();
const { banchoClient } = require('@tawan475/bancho.js');
const bancho = new banchoClient();
```

Adding event listeners

```js
bancho.once('ready', () => {
    console.log('Connected and logged in to bancho.');
    // Ready to send messages
});

bancho.on('message', (message) => {
    console.log(message.raw);
});

bancho.on('pm', (message) => {
    console.log("pm " + message.raw);
    if (message.content.startsWith("!ping")) {
        message.channel.send("pong!");
    }
});
```

Now, finally the last step... Login to bancho

```js
bancho.login({
    username: process.env.BANCHO_USERNAME,
    password: process.env.BANCHO_PASSWORD,
});
```

To see the finish code [It's here](https://github.com/tawan475/bancho.js/blob/main/example.js)