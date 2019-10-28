###JSX
* JSX looks like a template language but comes with the power of javascript. You can use it as you would use javascript.
* React separates concerns with loosely coupled units called “components”.
* After compilation, JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects.
* You can use JSX inside if statements and for loops, assign it to variables, accept it as arguments, and return it from functions.
* Use quotes to specify string literals.
* when embedding a JavaScript expression in an attribute.
* It uses camelCase instead of html syntax.

###Rendering Elements
Applications built with just React usually have a single root DOM node.
To render a React element into a root DOM node, pass both to ReactDOM.render().
Once you create an element, you can’t change its children or attributes, it cannot be changed.
The only way to update the UI is to create a new element, and pass it to ReactDOM.render().
React DOM compares the element and its children to the previous one, and only applies the DOM updates needed to bring the DOM to the desired state.