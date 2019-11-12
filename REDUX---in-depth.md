The main idea of Redux is that you describe how your state is updated over time in response to action objects, and 90% of the code you write is just plain JavaScript, with no use of Redux itself, its APIs, or any magic.

## Actions
* Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using store.dispatch().
* Actions are plain JavaScript objects that have a type property that indicates the type of action being performed.
* Action creators are exactly that—functions that create actions. It's easy to conflate the terms “action” and “action creator”, so do your best to use the proper term.
* In Redux, action creators simply return an action.
* Action creators trigger a dispatch
* To actually initiate a dispatch, pass the result (action returned by action creator) to the dispatch() function.

## Reducers
* Reducers specify how the application's state changes in response to actions sent to the store. 
* Actions only describe what happened, but don't describe how the application's state changes.
* The reducer is a pure function that takes the previous state and an action, and returns the next state.
* The reducer must be pure. Given the same arguments, it should calculate the next state and return it. No surprises. No side effects. No API calls. No mutations. Just a calculation.
* Using combineReducers() takes an object of keys with values of reducers and combines them together.