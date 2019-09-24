## router.param()
* adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function.
* parameters of callback function are:
  * req 
  * res 
  * next
  * value of the name parameter
  * name of the parameter.

## mongoose has 4 types of middleware
* document middleware
   this refers to document
* model middleware
   this refers to query
* aggregate middleware
   this refers to aggregation object
* query middleware
   this refers to the model

mongoose middleware is useful for atomizing model logic
* complex validation
* removing dependent documents
* asynchronous defaults
* asynchronous tasks that a certain action triggers