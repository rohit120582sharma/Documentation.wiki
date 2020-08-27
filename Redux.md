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







## Principals
#### Single Source of Truth
* Redux uses only one store for all its application state. Since all state resides in one place, Redux calls this the **single source of truth**.
* The **store** is created using **createStore** with one **reducer** function.

#### State is Read-Only
* The only way to mutate the state is to emit an **action**, an object describing what happened. This means the application cannot modify the state directly.

#### Changes are made with Reducers
* **Reducers** are **Pure** function which handle dispatched actions and can actually change the state.
* **Reducers** are called each time actions are dispatched. Since the returned state from a reducer will become our new state in the store, Redux always expects reducers to return state.
* Characteristics of a **Pure** Function:
    * Always return the same result if the same arguments are passed in
    * Depend only on the arguments passed into them
    * Not mutate its input **state** argument directly
    * Return any value besides **undefined**
    * Never produce any side effects

***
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



