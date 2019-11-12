## Middleware
* Middleware provides a third-party extension point between dispatching an action, and the moment it reaches the reducer.
* Basically, you can wrap your dispatcher in functions that will log or catch errors by passing the action/state/err into functions and doing something with it. The middleware exists as functions surrounding the dispatcher.

## Hooks
1. useSelector()
* Allows you to extract data from the Redux store state, using a selector function.
* The selector will be called with the entire Redux store state as its only argument. 
* The selector will be run whenever the function component renders.

1. useDispatch()
* This hook returns a reference to the dispatch function from the Redux store. You may use it to dispatch actions as needed

1. useStore()
* This hook returns a reference to the same Redux store that was passed in to the <Provider> component.
