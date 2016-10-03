**EclairJS Nashorn** is part of the **EclairJS** project and is being developed in parallel with **EclairJS Node**.

The purpose of **EclairJS Nashorn** is to expose the [Apache Spark](http://spark.apache.org) programming model to JavaScript.  It consists of an _interpreter_ which instantiates Nashorn, resolves Spark Java method references and initiates code evaluation and also a _Java wrapper_ which, along with Nashorn, execute lambda functions and handle type conversions on Worker nodes.

**EclairJS Nashorn** can be used independently from **EclairJS Node**.

Build the Nashorn JAR as specified in the [README](https://github.com/EclairJS/eclairjs-nashorn).  Once built, you can use the Nashorn JAR in the following three ways:

#### Using the EclairJS-Nashorn Jar
1. As mentioned in the README on the main page you can use the eclairJS script to:
 * Run a simple example to count words:
 ```bash
 bin/eclairJS examples/word_count.js
 ```
 or 
 * To enter REPL mode:
 ```bash
 bin/eclairJS
 eclairJS>var conf = new SparkConf().setAppName("Sample App").setMaster("local[*]");
 var sparkContext = new SparkContext(conf);
 ```

2. If you are comfortable with using **notebooks**, you can follow the section on _Usage with Jupyter Notebooks_ in the [README](https://github.com/EclairJS/eclairjs-nashorn) for this project to start to explore the **EclairJS Nashorn** API and work with Apache Spark through JavaScript.

3. Finally, you can use the **EclairJS Nashorn** Jar with [EclairJS Node](https://github.com/EclairJS/eclairjs-node), the other component to **EclairJS**.