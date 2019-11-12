## Spread Operator
... is used to spread out state in order to return all of it plus whatever is changed in the reducer action.

## Data Flow
Redux architecture revolves around a strict unidirectional data flow.
1) you call dispatch
2) redux store calls the reducer function you gave it
3) the root reducer may combine the output of multiple reducers into a single state tree.
4) redux store saves the complete state tree returned by the root reducer.

## combineReducers()
* The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore
* The resulting reducer calls every child reducer, and gathers their results into a single state object. 
* The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers()
* You can control state key names by using different keys for the reducers in the passed object. For example, you may call combineReducers({ todos: myTodosReducer, counter: myCounterReducer }) for the state shape to be { todos, counter }.
* A popular convention is to name reducers after the state slices they manage, so you can use ES6 property shorthand notation: combineReducers({ counter, todos }). This is equivalent to writing combineReducers({ counter: counter, todos: todos }).

#### Arguments:
* reducers (Object): An object whose values correspond to different reducing functions that need to be combined into one.
#### Returns:
* (Function): A reducer that invokes every reducer inside the reducers object, and constructs a state object with the same shape.