Start it by calling `start()` method:
```node
const RS = new RotorServer();
RS.start({
    ready: function () {
        ...
    },
    config: {
        "server_port": 1507,
        "redis_port": 6379,
        "db_name": "myDatabase",
        "debug": true
    }
});
```