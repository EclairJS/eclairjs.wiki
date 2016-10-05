This short guide should serve to get you up and running with **EclairJS Client**.  To get started with **EclairJS Client** you can either:

* use the [Dockerfile](Using-the-Docker-Container) that exists for this project or
* [manually setup](Build-and-Package) your environment from scratch

## Running the EclairJS Client example(s)

Once you have an **EclairJS** environment setup, start in the directory where you cloned the **EclairJS Client** project into or in the Docker Container under _&lt;path_to_eclair-node_root&gt; ONCE WE FINALIZE_.

```bash
node install express
cd examples/wordcount
node --harmony index.js
```

Then point your browser to [`http://localhost:3000/`](http://localhost:3000/)