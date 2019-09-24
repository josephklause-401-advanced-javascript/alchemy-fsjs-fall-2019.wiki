When routing methods decide that the request requires the specific HTTP request method (ie app.post, get etc), it calls the callback function (middleware) of its parameters. A method can also have more than one callback function. In that situation, each call back needs to be passed in next as an argument, and next() needs to be called in the function to get to the next one.

app.all is a method that handles all HTTP request Methods

Route parameters are named URL segments used to capture values specified at their position in the URL. The values are populated in the req.params object with the name of the route parameter as their key.


###  Route Handlers
* You can provide multiple functions that behave like middleware to handle a request. They may invoke next('route') to bypass the remaining route callbacks. You can use this mechanism to impose pre-conditions on a route. 
* Route handlers can be in the form of a function, an array of functions, or combination of both.

You can create chainable route handlers for a route path by using app.route()