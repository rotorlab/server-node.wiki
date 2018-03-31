Some configuration values are needed for Rotor server:
```json
// default values
{
    "server_port": 1507,
    "redis_port": 6379,
    "db_name": "database",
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
    config: {
        "server_port": 1507,
        "redis_port": 6379,
        "db_name": "myDatabase",
        "debug": true
    }
});
```