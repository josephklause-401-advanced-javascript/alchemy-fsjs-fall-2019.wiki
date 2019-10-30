* setState() is the only legitimate way to update state after the initial state setup.
* reconciliation process is the way React updates the DOM, by making changes to the component based on the change in state.
* The reconciliation process does not necessarily change the entire tree, except in a situation where the root of the tree is changed.
* Just as you pass objects to setState(), you can also pass functions, and that is the way out of the situation above.
* Do not depend on this.state immediately after calling setState() and make use of the updater function instead.
* You can use classes or functions to create components. If you use classes you need to extend React.Component. It seems like all the problems with using functions (not being able to getState/getLifecycle) have been added with the React 16.8 Hooks update.

###Handling Events
* React is different than html:

React events are named using camelCase, rather than lowercase.
   With JSX you pass a function as the event handler, rather than a string.

* When you define a component using an ES6 class, a common pattern is for an event handler to be a method on the class.
* You have to bind the this in callback functions

###Three things to know about setState
* Do not update state directly
* State updates may be asynchronous

   To fix this: use a second form of setState() that accepts a function rather than an object. That function will receive the 
   previous state as the first argument, and the props at the time the update is applied as the second argument.

* State updates are merged

Data flows down
State flows up


