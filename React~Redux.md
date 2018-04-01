+ Introduction
	+ Redux is a great pattern for centralizing state management with immutable data structures. This concept is called `Single Source of Truth`.
	+ Redux is all about simplyfying how we store and update application state. It also ensures a one-directional flow, by making the state read-only.
	+ Principals
		+ Single Source of Truth
			+ Redux uses only one store for all its application state. Since all state resides in one place, Redux calls this the `single source of truth`.
			+ The store is created with one reducer.
		+ State is Read-Only
			+ The only way to mutate the state is to emit an action, an object describing what happened.
			+ This means the application cannot modify the state directly. Instead, `actions` are dispatched to express an intent to change the state in the store.
		+ Changes are made with Pure Functions
			+ Reducers are functions that you write which handle dispatched actions and can actually change the state. Reducer is also called each time actions are dispatched. Since the returned state from a reducer will become our new state in the store, Redux always expects reducers to return state.
			+ Reducers should be written as `pure` functions, a function with the following characteristics:
				+ It does not make outside network or database calls.
				+ Its return value depends solely on the values of its parameters.
				+ Its arguments should be considered "immutable", meaning they should not be changed.
				+ Calling a pure function with the same set of arguments will always return the same value.
	+ References
	+ Install
		```
		npm install --save redux react-redux
		```

+ Connecting React to Redux
	+ The setup
		+ The different parts of the app need to be wired up together. This happens in setup.
		+ Get the store ready
			+ First needs to create the store, telling it what root reducer to use, using `createStore()`. This root reducer already has a team of reducers which report to it. It assembled that team of reducers using `combineReducers()`.
		+ Set up the communication between the store and the components
			+ To connect the `store` to the views, Redux needs something to bind the two together. The view layer binding introduces three concepts:
			+ Provider component
				+ If we want to link our React application with the redux store, we first have to let our app know that this store exists. This is where we come to the first major part of the `react-redux` library, which is the `Provider`.
				+ `Provider` is a React component given to us by the `react-redux` library. It serves just one purpose : to “provide” the store to its child components. So we put our `<App>` component within `<Provider>` component.
			+ Connect component
				+ Now that we have “provided” the redux store to our application, we can now connect our components to it using `connect()`.
				+ It is a function provided by react-redux. If a smart component wants to get state updates, it wraps itself using `connect()`. Then the connect function will set up all the wiring for it, using the selector.
				+ It’s important to note that only components within the `Provider` can be connected.
			+ Selector functions
				+ These functions uses `connect()` to map the stores state and dispatch to the props of a component. The `mapStateToProps` and `mapDispatchToProps` are both pure functions that are provided the stores “state” and “dispatch” respectively.
		+ Prepare the action callbacks
			+ To make it easier for dumb components to work with actions, the smart components can setup action callbacks by using `bindActionCreators()`. This way, they can just pass down a callback to the dumb component. The action will be automatically dispatched after it is formatted.
	+ The data flow
		+ Now that the application is set up, the user can start interacting with it. Let’s trigger an action to see the data flow.
			+ The view requests an action. The action creator formats it and returns it. The action is either dispatched automatically (if `bindActionCreators()` was used in setup), or the view dispatches the action.
			+ The store receives the action. It sends the current state tree and the action to the root reducer.
			+ The root reducer cuts apart the state tree into slices. Then it passes each slice to the subreducer that knows how to deal with it.
			+ The subreducer copies the slice and makes changes to the copy. It returns the copy of the slice to the root reducer.
			+ Once all of the subreducers have returned their slice copies, the root reducer pastes all of them together to form the whole updated state tree, which it returns to the store. The store replaces the old state tree with the new one.
			+ The store tells the view layer binding that there’s new state.
			+ The view layer binding asks the store to send over the new state and triggers a rerender.

	```JavaScript
	/*------------------------------
	counterReducer.js
	------------------------------*/
	const initialState = {
		counter: 5
	};
	const reducer = (state=initialState, action)=>{
		switch(action.type){
			case 'INCREMENT_COUNTER':
				return {
					...state,
					counter: (state.counter + 1)
				};
			case 'DECREMENT_COUNTER':
				return {
					...state,
					counter: (state.counter - 1)
				};
			case 'ADD_COUNTER':
				return {
					...state,
					counter: (state.counter + action.payload.value)
				};
			case 'RESET_COUNTER':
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

	class Counter extends Component {
		render(){
			return (
				<div>
					<div className="Counter">Counter: {this.props.counter}</div>
					<div className="btn-group">
						<button onClick={this.props.onIncrementCounter}>Increment</button>
						<button onClick={this.props.onResetCounter}>Reset</button>
					</div>
				</div>
			);
		}
	}

	/* Get a slice of state from Application state */
	const mapStateToProps = (state)=>{
		return {
			counter: state.ctr.counter
		};
	}
	/* Dispatch actions to store */
	const mapDispatchToProps = (dispatch)=>{
		return {
			onIncrementCounter: ()=>{
				dispatch({
					type: 'INCREMENT_COUNTER'
				});
			}
			onResetCounter: (value)=>{
				dispatch({
					type: 'RESET_COUNTER'
				});
			}
		};
	}

	export default connect(mapStateToProps, mapDispatchToProps)(Counter);
	```