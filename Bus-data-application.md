# Project enhancements
* Hadoop was added to the project, both because it will be needed later for reading Amazon S3 files and because it includes the Joda library that is used for date handling, which is used already now
* BusRouteData for hosting the bus route data case classes
* BusActivity for hosting bus activity case classes and the bus activity converter
* RouteConverter for processing BusRoute and BusActivity files
* WeatherData added or processing localweather files
* Util contains helpers for compressing and decompressing strings with gzip
* Jackson library (already present in the initial set-up) will be used for de-serializing test data formatted as JSON
* Note that since the dependencies are added as "provided" they need to be either provided by the environment (Spark installation) or as spark-submit command-line arguments. The up-side is that the size of the JAR remains small.


