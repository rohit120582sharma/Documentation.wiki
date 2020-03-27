Redux is a great pattern for centralizing state management with immutable data structures. This concept is called **Single Source of Truth**.

Redux is all about simplyfying how we store and update application state. It also ensures a one-directional flow, by making the state read-only.


#### Install
We need to install **redux** package to build the store and **react-redux** package that will help us to tie together **react** and **redux**.

```bash
$ npm install --save redux
$ npm install --save react-redux
```


#### References
* [https://redux.js.org/introduction](https://redux.js.org/introduction)
* [https://github.com/markerikson/react-redux-links](https://github.com/markerikson/react-redux-links)
* [https://github.com/markerikson/redux-ecosystem-links](https://github.com/markerikson/redux-ecosystem-links)
***
<br />







# Principals
### Single Source of Truth
Redux uses only one store for all its application state. Since all state resides in one place, Redux calls this the **single source of truth**.

The **store** is created with one **reducer**.

<br />



### State is Read-Only
The only way to mutate the state is to emit an **action**, an object describing what happened.

This means the application cannot modify the state directly. Instead, **actions** are dispatched to express an intent to change the state in the store.

<br />



### Changes are made with Pure Functions
**Reducers** are functions which handle dispatched actions and can actually change the state. **Reducer** is also called each time actions are dispatched. Since the returned state from a reducer will become our new state in the store, Redux always expects reducers to return state.

Reducers should be written as **pure** functions, a function with the following characteristics:
* It does not make outside network or database calls.
* Its return value depends solely on the values of its parameters.
* Its arguments should be considered **"immutable"**, meaning they should not be changed.
* Calling a pure function with the same set of arguments will always return the same value.

***
<br />







# Setup
The different parts of the app need to be wired up together. This happens in setup.

### Define actions
Actions are plain objects describing what happens in the app, and serve as the sole way to describe an intention to mutate the data.

The only way to modify the state is through emitting an **action** to **store**, which is an object that describes what should change.

<br />



### Define reducers
The reducer function is responsible to return a representation of the state of the application.

When an action is dispatched, a **Reducer** is the function that actually changes the state appropriate to that action – or returns the existing state if the action is not applicable to that reducer. The reducer function will be called with the current state of the application and the action that causes the state to update.

Individual reducers are combined into a single **rootReducer** to create the discrete properties of the state. each reducer manages independent parts of the state. The **combineReducers** helper function turns an object whose values are different reducing functions into a single reducing function you can pass to **createStore**.

The resulting reducer calls every child reducer, and gathers their results into a single **state** object. The **state** produced by **combineReducers()** namespaces the states of each reducer under their keys as passed to it.

<br />



### Create a store
Then needs to create the store, telling it what root reducer to use, using **createStore()**. This root reducer already has a team of reducers which report to it.

The **Store** is the thing that brings it all together: it represents the state by using the **rootReducer**, any middleware (**Thunk** in our case), and allows you to actually dispatch actions.

<br />



### Create action creators
It is another common convention that, instead of creating action objects inline in the places where you dispatch the actions, you would create functions generating them.

**Action Creators** are the functions that are dispatched to emit a change – all they do is return an action. Action creators let you decouple additional logic around dispatching an action, from the actual components emitting those actions.

Handle side-effects outside of the reducer in the action creators.

<br />



### Tie the store to our React views
To connect the **store** to the views, Redux needs something to bind the two together. The view layer binding introduces three concepts:

#### Provider component
If we want to link our React application with the redux store, we first have to let our app know that this store exists. This is where we come to the first major part of the react-redux library, which is the **Provider**.

**Provider** is a React component given to us by the **react-redux** library. It serves just one purpose : to “provide” the store to its child components. So we put our **<App>** component within **<Provider>** component.

#### Connect component
Now that we have “provided” the redux store to our application, we can now connect our components to it using **connect()**.

It is a function provided by react-redux. If a smart component wants to get state updates, it wraps itself using **connect()**. Then the connect function will set up all the wiring for it, using the selector.

It’s important to note that only components within the **Provider** can be connected.

#### Selector functions
These functions uses **connect()** to map the stores state and dispatch to the props of a component. The **mapStateToProps** and **mapDispatchToProps** are both pure functions that are provided the stores “state” and “dispatch” respectively.

<br />



### Prepare the action callbacks
To make it easier for dumb components to work with actions, the smart components can setup action callbacks by using **bindActionCreators()**. This way, they can just pass down a callback to the dumb component. The action will be automatically dispatched after it is formatted.

***
<br />







# The data flow
Now that the application is set up, the user can start interacting with it. Let’s trigger an action to see the data flow.

* The view requests an action. The action creator formats it and returns it. The action is either dispatched automatically (if **bindActionCreators()** was used in setup), or the view dispatches the action.

* The store receives the action. It sends the current state tree and the action to the root reducer.

* The root reducer cuts apart the state tree into slices. Then it passes each slice to the sub-reducer that knows how to deal with it.

* The sub-reducer copies the slice and makes changes to the copy. It returns the copy of the slice to the root reducer.

* Once all of the sub-reducers have returned their slice copies, the root reducer pastes all of them together to form the whole updated state tree, which it returns to the store. The store replaces the old state tree with the new one.

* The store tells the view layer binding that there’s new state.

* The view layer binding asks the store to send over the new state and triggers a re-render.

<br />



```JavaScript
/*------------------------------
actionTypes.js
------------------------------*/
export const COUNTER_INCREMENT = 'COUNTER_INCREMENT';
export const COUNTER_DECREMENT = 'COUNTER_DECREMENT';
export const COUNTER_ADD = 'COUNTER_ADD';
export const COUNTER_SUBTRACT = 'COUNTER_SUBTRACT';
export const COUNTER_RESET = 'COUNTER_RESET';
```



```JavaScript
/*------------------------------
actionCreators.js
------------------------------*/
import * as actionTypes from './actionTypes';

export const counterIncrement = ()=>{
	return {
		type: actionTypes.COUNTER_INCREMENT
	};
}
export const counterDecrement = ()=>{
	return {
		type: actionTypes.COUNTER_DECREMENT
	};
}
export const counterAdd = (val)=>{
	return {
		type: actionTypes.COUNTER_ADD,
		payload: {
			value: val
		}
	};
}
export const counterSubtract = (val)=>{
	return {
		type: actionTypes.COUNTER_SUBTRACT,
		payload: {
			id: val
		}
	};
}
export const counterReset = ()=>{
	return {
		type: actionTypes.COUNTER_RESET
	};
}
```



```JavaScript
/*------------------------------
counterReducer.js
------------------------------*/
import * as actionTypes from './actionTypes';

const initialState = {
	counter: 5
};
const reducer = (state=initialState, action)=>{
	switch(action.type){
		case actionTypes.COUNTER_INCREMENT:
			return {
				...state,
				counter: (state.counter + 1)
			};
		case actionTypes.COUNTER_DECREMENT:
			return {
				...state,
				counter: (state.counter - 1)
			};
		case actionTypes.COUNTER_ADD:
			return {
				...state,
				counter: (state.counter + action.payload.value)
			};
		case actionTypes.COUNTER_RESET:
			return {
				...state,
				counter: 0
			};
		default:
			return state;
	}
}
export default reducer;
```



```JavaScript
/*------------------------------
index.js
------------------------------*/
import React from 'react';
import ReactDOM from 'react-dom';
import registerServiceWorker from './registerServiceWorker';

import { createStore, combineReducers } from 'redux';
import { Provider } from 'react-redux';
import counterReducer from './counterReducer';

import App from './App.js';

// Combine reducer and create store
const rootReducer = combineReducers({
	ctr: counterReducer
});
const store = createStore(rootReducer);

ReactDOM.render(<Provider store={store}><App /></Provider>, document.getElementById('root'));
registerServiceWorker();
```



```JavaScript
/*------------------------------
App.js
------------------------------*/
import React, { Component } from 'react';
import Counter from '../Counter/Counter';
class App extends Component {
	render(){
		return (
			<div className="App">
				<Counter></Counter>
			</div>
		);
	}
}
export default App;
```



```JavaScript
/*------------------------------
Counter.js
------------------------------*/
import React, { Component } from 'react';

import { connect } from 'react-redux';
import * as actionCreators from './actionCreators';

class Counter extends Component {
	render(){
		return (
			<div>
				<div className="Counter">Counter: {this.props.counter}</div>
				<div className="btn-group">
					<button onClick={this.props.counterIncrementDispatcher}>Increment</button>
					<button onClick={this.props.counterResetDispatcher}>Reset</button>
				</div>
			</div>
		);
	}
}

// Get a slice of state from Application state stored in "store"
const mapStateToProps = (state)=>{
	return {
		counter: state.ctr.counter
	};
}

// Dispatch actions to store
const mapDispatchToProps = (dispatch)=>{
	return {
		counterIncrementDispatcher: ()=>{
			dispatch(actionCreators.counterIncrement());
		}
		counterResetDispatcher: (value)=>{
			dispatch(actionCreators.counterReset());
		}
	};
}

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```



