# This page is to document, discuss and possible solutions for short comings of the Java JavaScript interoperability in Java8

### Extending a Spark Lambda function, Nashorn does not support extending Java class that extends java.io.Serializable
Spark processing id accomplished by providing Lambda functions to Spark class for example RDD
````
 JavaRDD complete_ratings_data = complete_ratings_raw_data.filter(new Function<String, Boolean>() {
            public Boolean call(String line) {
                if (line.equals(complete_ratings_raw_data_header)) {
                    return false;
                } else {
                    return true;
                }
            }
        });
````
In the Example above we are implementing the ````org.apache.spark.api.java.function.Function```` class
The  [Nashorn Documentation](https://wiki.openjdk.java.net/display/Nashorn/Nashorn+extensions) states that we can implement/extend a Java class by either
````
// This syntax is primarily used to support anonymous class-like syntax for
// Java interface implementation as shown below.
 
var r = new java.lang.Runnable() {
    run: function() { print("run"); }
}
````
or 
````

var ArrayList = Java.type("java.util.ArrayList")
var ArrayListExtender = Java.extend(ArrayList)
var printSizeInvokedArrayList = new ArrayListExtender() {
    size: function() { print("size invoked!"); }
}
````
So for ````org.apache.spark.api.java.function.Function```` we would have code like:
````
 var jsFunc = new org.apache.spark.api.java.function.Function() {
        call: function(line) {
            return line != "userId,movieId,rating,timestamp"; //complete_ratings_raw_data_header;
        }
    }
 var xx = complete_ratings_raw_data_JavaObj.filter(boolFunctionExtender);
```` 
or 
````
    var sparkFunction = Java.type("org.apache.spark.api.java.function.Function")
    var sparkFunctionExtender = Java.extend(sparkFunction)

    var boolFunctionExtender = new sparkFunctionExtender() {
        call: function(line) {
            return line != "userId,movieId,rating,timestamp"; //complete_ratings_raw_data_header;
        }
    }
    var xx = complete_ratings_raw_data_JavaObj.filter(boolFunctionExtender);
````
will throw the exception ````Exception in thread "main" java.lang.RuntimeException: org.apache.spark.SparkException: Task not serializable ````