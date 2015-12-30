# Introduction
The sample project uses [Scala](http://scala-lang.org/) as its programming language. Scala is the native language of Spark, and also well suited for parallel programming. Spark supports also Java and Python. Check out the [Spark programming guide](http://spark.apache.org/docs/latest/programming-guide.html) for further details.

# Pre-requisites
* Java 7, or greater
* Scala 2.10 (used instead of the current 2.11 since it's the Amazon default) [Download](http://www.scala-lang.org/download/2.10.6.html)
* SBT (Scala build tool): [Set-up instructions](http://www.scala-sbt.org/release/tutorial/Setup.html)
* Apache Spark 1.5.2: [Download](http://spark.apache.org/downloads.html)
    * 1) Spark release 1.5.2
    * 2) Package type: pre-built for Hadoop 2.6)
* A good IDE with Scala support will help. I use InttelliJ Idea with the Scala plugin. [Scala-IDE](http://scala-ide.org/) is another good alternative.

# About the project files
* In order to be able to build an "uber-jar" with all dependencies bundled, ```sbt-assembly```plugin is included in ```project/plugins.sbt```
* The main build file is ```build.sbt```
    * Project dependencies are set with ```libraryDependencies ++= Seq("org.apache.spark" %% "spark-core" % "1.5.2" % "provided", ...```
    * By setting the dependencies as "provided" they won't be included in the JAR, but need to be provided either by the Spark installation or from the Spark submit command line (by using ```--packages``` command line argument)
    * The lines with ```dependencyOverrides +=  ...``` are needed to override the versions for transitive dependencies
    * The line with ```assemblyOption in assembly := ...```is there to exclude Scala JARs from the assembly as they are provided by Spark
* Debugging (provided by log4j) level can be set in ```$SPARKHOME/conf/log4j.properties``` (```log4j.properties.template``` can be used as the starting point)
    * ```log4j.rootCategory=INFO, console``` controls the log level (```WARN, INFO, DEBUG```are valid log levels)
* Sample data is stored in ```src/test/resources/```
    * Note that the file names contain the "Epoch day" (the number of calendar days since the Unix epoch) on which the file was created. Weather data is read on the following day, hence the epoch day is greater by one. And since the bus routes don't change that often, its epoch day is also different.

# Running the initial sample
* Switch to the branch ```p2-initial```
* Build the application with `sbt assembly`
* Run the application with
```$SPARKHOME/bin/spark-submit --class com.nuvostaq.bigdataspark.BusDataDriver target/scala-2.10/BigDataSpark-assembly-0.1.0.jar src/test/resources/BusRoute.16784.21.5.gz src/test/resources/localweather.16786.4.0.gz src/test/resources/BusActivity.16785.8.0.gz /tmp/sparkout```
    * Make sure spark-submit is either on the path or invoked with the full path
    * Note that the output directories (directory names build from the last entry) must not exist
* Among the debugging messages, there should be the following lines:
````
# route entries = 2
# weather entries = 1
# bus activity entries = 115
```
* The results will be stored in ```/tmp/sparkout.buses/``` (and ```**/sparkout.routes/ and **/sparkout.weather/```) as part-*

# Problem solving
* In case of weird SBT build issues, deleting the local Ivy cache (~/.ivy2/cache) might help (did for me)
* If you happen to have the Hadoop environment set up, then the file names and parameters refer to the Hadoop hdfs:// file system by default. In order to access the local file system, you need to use the absolute path with file://, e.g., file://$PWD/src/test/resources/localweather.16786.4.0.gz