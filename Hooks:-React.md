## Hooks
* Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.
* Hooks are functions that let you “hook into” React state and lifecycle features from function components.
* Hooks don’t work inside classes — they let you use React without classes.

## Some Examples
useState returns a pair: the current state value and a function that lets you update it. You can call this function from an event handler or somewhere else. It’s similar to this.setState
useEffect, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API.

## Two Rules
* Only call Hooks at the top level
* Only call Hooks from React function components or custom hooks

## Custom Hooks
* Hooks are a way to reuse stateful logic, not state itself. 
* Each call to a Hook has a completely isolated state — so you can even use the same custom Hook twice in one component.