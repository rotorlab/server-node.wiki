Some configuration values are needed for Rotor server:
```json
{
    "server_port": 1507,
    "redis_port": 6379,
    "db_name": "myDatabase",
    "debug": true
}
```
Implement it on `start()` method:
```node
const RotorServer = require('rotor-server');
const RS = new RotorServer();
RS.start({
    ready: function () {
        ...
    },
    config: {          // default values
        "server_port": 1507,
        "redis_port": 6379,
        "db_name": "database",
        "debug": true
    }
});
```
