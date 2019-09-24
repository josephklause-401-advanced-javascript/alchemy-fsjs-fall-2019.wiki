### Express Middleware
Express middleware are functions that have access to the request object, the response object, and the next middleware in an express server.

Middleware functions can perform the following tasks:
* Execute any code.
* Make Changes to the request and the response objects
* End the request-response cycle
* Call the next middleware function in the stack

### Routing
* Routing refers to how an application's endpoints (URLs) respond to client requests.
* Route Paths define the endpoint at which the requests can be made.
* Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.