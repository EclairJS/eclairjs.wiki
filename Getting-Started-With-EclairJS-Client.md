This short guide should serve to get you up and running with **EclairJS Client**.  To get started with **EclairJS Client** you can either:

* use the [Dockerfile](Using-the-Docker-Container) that exists for this project or
* [manually setup](Build-and-Package) your environment from scratch

## Running the EclairJS Client example(s)

Once you have an **EclairJS** environment setup, start in the directory where you cloned the **EclairJS** project.
```bash
cd examples
npm install

#can remove --docker if not running your own server.
./run.sh --docker ml/generalizedlinearregression.js
```

Then point your browser to [`http://localhost:3000/`](http://localhost:3000/)