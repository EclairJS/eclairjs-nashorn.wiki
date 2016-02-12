We have been having several design discussions around [Issue 12](https://github.com/EclairJS/eclairjs-nashorn/issues/12) and wanted to have a place to capture the architectural proposals/ideas that we are investigating as it is a relatively complicated problem to solve.  The main crux of the issue is we need a way to pass any modules required by a user that are used in lambda functions from the driver to the worker node that will execute the function.  For example consider the following:
```javascript
var sc = new SparkContext("local[*]", "Linear Regression Test");

var data = sc.textFile("examples/data/lpsa.data").cache();
var scopeVars = {};
var parsedData = data.map( function(s) {
    var parts = s.split(",");
    var features = parts[1].split(" ");
    return new LabeledPoint(parts[0], new DenseVector(features));
 });
var t = parsedData.take(5);
print("take 5 = " + JSON.stringify(parsedData.take(5)));
```
The LabeledPoint and DenseVector used in the map function need to be "required" so they are available on the worker node.

##### Issues with using "requires"
We investigated the use of "amp/requires", the key drawback to this approach is knowledge of the variable that the required result is assigned to for use in the LAMDA functions.
```javascript
var myLP = require(""LabeledPoint");
var DenseVector = require(""DenseVector");
var sc = new SparkContext("local[*]", "Linear Regression Test");

var data = sc.textFile("examples/data/lpsa.data").cache();
var scopeVars = {};
var parsedData = data.map( function(s) {
    var parts = s.split(",");
    var features = parts[1].split(" ");
    /*
     * We need to know that the user assigned LabeledPoint to myLP and duplicate the 
     * the require in the LAMDA 
     */
    return new myLP(parts[0], new DenseVector(features));
 });
var t = parsedData.take(5);
print("take 5 = " + JSON.stringify(parsedData.take(5)));
```  


#### Proposal 1:
* We currently load all of our Spark files in SparkBootstrap.js so they are all available on the driver.  This will stay the same.
* Add a method to our SparkContext wrapper for which the user can add files to be used in lambda functions (e.g. SparkContext.addJavaScriptFile(pathToLocalFile)).  The user will only have to call our addJavaScriptFile for only those modules used directly in lambdas.  This function will:
  * Call SparkContext.addFile() so that it will be available to the worker nodes that execute the lambda functions.
  * Keep track of what JavaScript modules have been added (e.g. 'required') by lambda functions (by className?).
* When we construct the wrapper for the lambda function we will consult SparkContext (or Utils??) to see what modules have been required for it and use SparkFiles.get(fileName) to find it's download location.
  * In org.eclairjs.nashorn.Utils.javaToJs() we invoke the JS function src.main.resources.Utils.createJavaWrapperObject() where we know the className that can be used to lookup what modules need to be added from previous addJavaScriptFile calls.