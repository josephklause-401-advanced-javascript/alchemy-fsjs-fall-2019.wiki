# HTTP and REST

### HTTP
* Hypertext Transfer Protocol
* allows for communication between a variety of hosts and clients
* supports a mixture of network configurations
* at the heart of web communications is the request message, sent via Uniform Resource Locators (URLs)

### Verbs
* GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
* POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
* PUT: update an existing resource. The payload may contain the updated data for the resource.
* DELETE: delete an existing resource.

### Errors
* 200: Successful
* 300: Redirection
* 400: Client Error
* 500: Server Error


## In Express

### Requests:
* req.body: get the request body.
* req.query: get the query fragment of the URL.
* req.originalUrl0
* req.host: reads the Host header field.
* req.accepts: reads the acceptable MIME-types on the client side.
* req.get OR req.header: read any header field passed as argument.

### Response
* res.status: set an explicit status code.
* res.set: set a specific response header.
* res.send: send HTML, JSON or an octet-stream.
* res.sendFile: transfer a file to the client.
* res.render: render an express view template.
* res.redirect: redirect to a different route. Express automatically adds the default redirection code of 302.