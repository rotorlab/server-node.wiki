Welcome to the Rotor `server-node` wiki!

Here you can find all info about how to build a simple API with few lines:

```node
var RotorServer = require('rotor-server');
var server = new RotorServer();
server.initCluster({
    start: function () {
        console.log("rotor server ready")
    },
    config: {
        server_port: 1507,
        redis_port: 6379,
        db_name: "database",
        log_dir: "logs/",
        debug: true
    }
});
```