```bash
npm install rotor-server --save
```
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
        db_name: "myDatabase",
        log_dir: "logs/",
        debug: true
    }
});
```
That's all you need for prepare your API. Of course you can add `Express` or whatever but remember to use different ports. 