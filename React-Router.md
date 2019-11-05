# React Router
* React Router has been broken into three packages: react-router, react-router-dom, and react-router-native.
* You almost never have to install react-router directly. That package provides the core routing components and functions for React Router applications. The other two provide environment specific (browser and React Native) components, but they both also re-export all of react-router's exports.

## Types of Routers
* '<BrowserRouter>' should be used when you have a server that will handle dynamic requests (knows how to respond to any possible URI)
* '<HashRouter>' should be used for static websites (where the server can only respond to requests for files that it knows about)

### History Object
Each router creates a history object, which it uses to keep track of the current location and re-render the website whenever that changes.

### Route
* '<Route>' component is the main building block of React Router. Anywhere that you want to only render content based on the location’s pathname, you should use a <Route> element.
* '<Route>' expects a path prop, which is a string that describes the pathname that the route matches 

### Match
When the route’s path matches, a match object is created:
* url: the matched part of the current location’s pathname
* path: the route's path
* isExact: path === pathname
* params: an object containing values from the pathname

### Switch
* '<Switch>' will iterate over its children elements (the routes) and only render the first one that matches the current pathname.

### Nested Routes
* Nested Routes are routes that are only rendered within a child component of a component that has been rendered by a route

### Link
* '<Link>', the URL will be updated and the rendered content will change without reloading the page
* '<Link>'s use the to prop to describe the location that they should navigate to