## Development Environment 
### IntelliJ IDEA 15
1. Check out the ````git checkout master```` branch
2. Download and Install  [IntelliJ IDEA 15 Ultimate](https://www.jetbrains.com/idea/download/) Ultimate is required for the mixed Java/JavaScript debugging.
3. Open IntelliJ from the menu "File -> open" When the Maven project is opened, IntelliJ will display the message "Maven projects need to be imported" select "Enable auto-import"
4. From the menu bar Run -> Edit Cnnfigurations…
5. Create a new new Java “Application” configuration.![intelliJ](images/server_intellij_run_config1.png)
6. Save SparkJS configuration.
7. From the menu "Run SparkJS" or "Debug SparkJS"

### Netbeans Java EE 8.1
1. Check out the ````git checkout master```` branch
2. Download and Install  [Netbeans Java EE 8.1](https://netbeans.org/downloads/) Jave EE is required for the mixed Java/JavaScript debugging.
3. From the menu bar "File -> Open" navigate to eclairjs-nashorn
4. From the menu bar "Run -> Set Project Configuration -> customize"
5. Select "Run" from the categories list ![netbeans](images/server_netbeans_run_config.png)
6. From the menu bar "Run -> Run Project (eclairjs-nshorn)" or "Debug Project (eclairjs-nashorn)"

### Logging
To enable EclaisJS logging add the ````-Dlog4j.configuration=file:"./src/main/resources/conf/log4j.prop"```` to you JVM arguments. 

## API Documentation
The documentation for JavaScript API's is generated from the source code using [JSDoc](http://usejsdoc.org/). To generate and update the published [API documentation](https://eclairjs.github.io/eclairjs/server/docs/jsdoc/):

1. Check out the ````git checkout master```` branch
1. ````cd server````
1. ````mvn package -Pdocs````
1. Commit updated docs to master ````git commit````.
1. Checkout ```git checkout gh-pages````
1. Rebase or merge from master ````git rebase master```` 
1. Commit changes ````git commit````
1. Verify changes were published, open browser to ````https://eclairjs.github.io/eclairjs/server/docs/jsdoc/````
1. When complete checkout master ````git checkout master````.

## Implementation Status
The list of what is yet to be implemented is [here](Server-implementation-scorecard)

## Architectural Design Proposals
* [Module loader for lambda functions running on worker nodes](Server-module-loading-with-require)
* [Proposals for module loader for lambdas in the server](Proposals-for-module-loader-for-lambdas-in-the-server)

## Performance
* [Current Performance](server-current-performance)
