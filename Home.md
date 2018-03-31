Welcome to the Rotor `server-node` wiki!

Here you can find all info about how to build a simple API with few lines. The 

**Rotor philosophy** states that the only needed requests are those that change data on databases. That means that the rest of requests you are imaging are replaced. How?

Rotor libraries are connected to Rotor and Redis servers. The first one controls object sharing queues, devices waiting for changes and all data edition on remote database. The second gives us Pub/Sub messaging pattern for data changes replication.

![schema](https://github.com/rotorlab/server-node/raw/feature/mongodb/schema.png)

