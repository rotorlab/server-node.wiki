<h1 id="sentinel"> Sentilen </h1>
One problem of the information management in multiple clusters is the out dated data. It means that some client requests will produce unexpected results on clusters.

Rotor works with two databases at the same time:
* `paths.json`: stores all devices listening objects and their pending queues
* `myDatabase.json`: stores clients data

Sentinel preloads both databases as associative arrays and supplies it to clusters.

```node
// getting data
let data = {};
data.path = "/chats/chatA";
data.method = "get";
data.database = "myDatabase";
let object = await this.ask('http://localhost:3000/', data);
```
```node
// updating data
let data = {};
data.path = "/chats/chatA";
data.method = "post";
data.database = "myDatabase";
data.content = "{...}";
await this.ask('http://localhost:3000/', data);
```

<h1 id="workflowschema"> Workflow Schema </h1>

![schema](https://github.com/rotorlab/server-node/raw/feature/mongodb/schema.png)
 
<h1 id="paths_models"> Paths and models </h1>
 
Objects are located by paths. Les