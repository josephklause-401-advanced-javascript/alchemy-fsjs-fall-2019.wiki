### Custom Hooks
* When we want to share logic between two JavaScript functions, we extract it to a third function. When we want to share stateful logic between two components, we extract it to an external hook.
* A custom Hook doesn’t need to have a specific signature. We can decide what it takes as arguments, and what, if anything, it should return. 
* Its name should always start with use so that you can tell at a glance that the rules of Hooks apply to it.
* Custom Hooks are a mechanism to reuse stateful logic (such as setting up a subscription and remembering the current value), but every time you use a custom Hook, all state and effects inside of it are fully isolated.
* Now that function components can do more, it’s likely that the average function component will become longer. This is normal — don’t feel like you have to immediately split it into Hooks. Spot cases where a custom Hook could hide complex logic behind a simple interface, or help untangle a messy component.

### Socket.io with react
React can be combined with Socket.io to create immediately responsive apps.