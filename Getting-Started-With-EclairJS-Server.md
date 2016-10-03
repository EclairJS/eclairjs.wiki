
The purpose of **EclairJS Server** is to expose the [Apache Spark](http://spark.apache.org) programming model to JavaScript.  It consists of an _interpreter_ which instantiates Nashorn, resolves Spark Java method references and initiates code evaluation and also a _Java wrapper_ which, along with Nashorn, execute lambda functions and handle type conversions on Worker nodes.

**EclairJS Server** can be used independently from **EclairJS Client**.

Build the Server JAR as specified in the [README](https://github.com/EclairJS/eclairjs/blob/master/server/README.md).  Once built, you can use the server JAR in the following three ways:

#### Using the EclairJS Server Jar
1. As mentioned in the README on the main page you can use the eclairjs.sh script to:
 * Run a simple example to count words:
 ```bash
 bin/eclairjs.ah examples/word_count.js
 ```
 or 
 * To enter REPL mode:
 ```bash
 bin/eclairjs.sh
 eclairJS>var conf = new SparkConf().setAppName("Sample App").setMaster("local[*]");
 var sparkContext = new SparkContext(conf);
 ```

2. If you are comfortable with using **notebooks**, you can follow the section on _Usage with Jupyter Notebooks_ in the [README](https://github.com/EclairJS/eclairjs/blob/master/server/README.md) for this project to start to explore the **EclairJS Server** API and work with Apache Spark through JavaScript.

3. Finally, you can use the **EclairJS Server** Jar with [EclairJS Client](https://github.com/EclairJS/eclairjs/blob/master/client/README.md), the other component to **EclairJS**.