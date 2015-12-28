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
* The main build file is ```build.sbt````
    * Project dependencies are set ```libraryDependencies ++= Seq("org.apache.spark" %% "spark-core" % "1.5.2" % "provided", ...```
    * By setting the dependencies as "provided" they won't be included in the JAR, but need to be provided either by the Spark installation or from the Spark submit command line (using ```--packages```)
    * The line with ```assemblyOption in assembly := ...```is there to exclude Scala JARs as they are provided by Spark
    * The lines with ```dependencyOverrides +=  ...``` are needed to override the versions for transitive dependencies
* In order to be able to build an "uber-jar" with all dependencies bundled, ```sbt-assembly```plugin is included in ```project/plugins.sbt```

# Running the initial sample
* Switch to the branch "p2-initial"
* Build the application with `sbt assembly`
* Run the application with
```$SPARKHOME/spark-submit --class com.nuvostaq.bigdataspark.BusDataDriver target/scala-2.10/BigDataSpark-assembly-0.1.0.jar src/test/resources/BusRoute.16784.21.5.gz src/test/resources/localweather.16786.4.0.gz src/test/resources/BusActivity.16785.8.0.gz ~/tmp/sparkout```
    * Make sure spark-submit is either on the path or invoked with the full path
    * Note that the output directories (directory names build from the last entry) must not exist
* Among the debugging messages, there should be the lines:
````
# route entries = 2
# weather entries = 1
# bus activity entries = 115
```
* The results will be stored in ~/tmp/sparkout.sparkout.buses (and sparkout.routes and sparkout.weather)