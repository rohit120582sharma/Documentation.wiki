# Introduction
`redux-saga` is a library that aims to make application side effects (i.e. asynchronous things like data fetching and impure things like accessing the browser cache) easier to manage, more efficient to execute, simple to test, and better at handling failures.

A saga is like a separate thread in your application that is solely responsible for side effects.

`redux-saga` is a redux middleware, it can handle all the normal Redux actions and it can dispatch Redux actions as well.

It uses an ES6 feature called `Generators` to make those async code look more synchronous making it easier to read, write, and test.


### Watchers & Workers
The main saga file is usually split into two different classes of sagas: workers & watchers.

Watcher saga's see every action that is dispatched to the redux store, if it matches the action they are told to handle, they assign it to their worker saga.


### References
* [https://redux-saga.js.org/](https://redux-saga.js.org/)
* [https://redux-saga.js.org/docs/api/](https://redux-saga.js.org/docs/api/)
* [https://redux-saga.js.org/docs/ExternalResources.html](https://redux-saga.js.org/docs/ExternalResources.html)
***
<br />







# Getting started
## Install
```Console
npm install --save redux-saga
```



## Create a Saga that watches for actions and triggers an API call
```JavaScript
/*-----------------------------
sagas.js
-----------------------------*/
import { call, put, takeEvery, takeLatest } from 'redux-saga/effects';
import Api from '...';


// worker Saga: will be fired on USER_FETCH_REQUESTED actions
function* workerFetchUser(action) {
	try{
		const user = yield call(Api.fetchUser, action.payload.userId);
		yield put({type: "USER_FETCH_SUCCEEDED", user: user});
	}catch(e){
		yield put({type: "USER_FETCH_FAILED", message: e.message});
	}
}


/*
	Starts workerFetchUser on each dispatched "USER_FETCH_REQUESTED" action.
	Allows concurrent fetches of user.
*/
function* watchFetchUser() {
	yield takeEvery('USER_FETCH_REQUESTED', workerFetchUser);
}


/*
	Alternatively you may use takeLatest.

	Does not allow concurrent fetches of user. If "USER_FETCH_REQUESTED" gets
	dispatched while a fetch is already pending, that pending fetch is cancelled
	and only the latest one will be run.
*/
function* watchFetchUser() {
	yield takeLatest('USER_FETCH_REQUESTED', workerFetchUser);
}


export default watchFetchUser;
```



## Connect it to the Redux Store using the `redux-saga` middleware
```JavaScript
/*-----------------------------
index.js
-----------------------------*/
import { createStore, applyMiddleware } from 'redux';
import createSagaMiddleware from 'redux-saga';
import watchFetchUser from './sagas';

// create the saga middleware
const sagaMiddleware = createSagaMiddleware();

// mount it on the Store
const store = createStore(rootReducer, applyMiddleware(sagaMiddleware));

// then run the saga
sagaMiddleware.run(watchFetchUser);

// render the application
```
***
<br />







# Basic Concepts
redux-saga provides us with a few different "effects" and helper methods that scoot things along.

## Saga Helpers
### takeEvery
takes every matching action and runs the instructed saga, can run concurrent tasks.
```JavaScript
function* watchLastAction(){
	yield takeEvery('ACTION', workerSagaToRun);
}
```

### takeLatest
takes every matching action and runs the instructed saga but cancels any previous saga task if it is still running
```JavaScript
function* watchLastAction(){
	yield takeLatest('ACTION', workerSagaToRun);
}
```



## Effect Creators
### call
runs a function, if it returns a promise, pauses the saga until the promise is resolved. It is used when we need to get data asynchronously, and might need to do some stuff in between (like when you use fetch to make an API call). It takes two arguments - a callback, and an optional spread of additional arguments

### put
tells the middleware to dispatch an action to the Redux store.

### Others
fork, select, race, spawn, join, cancel

```JavaScript
function* effect(){
	let result = yield call(fnToRun, optionalArgsToPassToFn);
	yield put(actionCreators.actionToDispatch(result));
}
```



