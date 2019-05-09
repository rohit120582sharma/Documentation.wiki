_**Redux-saga**_ is a redux _**middleware**_ library, that is designed to make handling _**side effects**_ (i.e. asynchronous things like data fetching and impure things like accessing the browser cache) in your redux app nice and simple. It achieves this by leveraging an _**ES6**_ feature called _**Generators**_, allowing us to write asynchronous code that looks synchronous, and is very easy to test.

_**Redux-Saga**_ forms a wrapper around _**generators**_ that simplify managing promises.

A saga is like a separate thread in your application that is solely responsible for _**side effects**_ and it can handle all the normal Redux _**actions**_ and it can dispatch Redux _**actions**_ as well.

An additional important note is that it works without Redux. Even though Redux is right in the name and it's by default a Redux middleware, it can be configured to consume any action string. It is so useful and its uses go well beyond simple Redux applications.

<br />

### Watchers & Workers
The main saga file is usually split into two different classes of sagas: _**workers**_ & _**watchers**_.

_**Watcher**_ saga's see every _**action**_ that is dispatched to the redux _**store**_, if it matches the action they are told to handle, they assign it to their _**worker**_ saga.

<br />

### References
* [https://redux-saga.js.org/](https://redux-saga.js.org/)
* [https://redux-saga.js.org/docs/api/](https://redux-saga.js.org/docs/api/)
* [https://redux-saga.js.org/docs/ExternalResources.html](https://redux-saga.js.org/docs/ExternalResources.html)

***
<br />







## Installing and Configuring
If you want to include _**redux-saga**_ as part of your project’s, you can do so using npm:

```Console
npm install --save redux-saga
```

Then add the middleware to your Redux _**store**_:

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







## Integration
Create a Saga that watches for actions and triggers an API call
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

***
<br />







## Basic Concepts
redux-saga provides us with a few different "effects" and helper methods that scoot things along.

<br />


### Saga Helpers
#### takeEvery
takes every matching action and runs the instructed saga, can run concurrent tasks.
```JavaScript
function* watchLastAction(){
	yield takeEvery('ACTION', workerSagaToRun);
}
```

#### takeLatest
takes every matching action and runs the instructed saga but cancels any previous saga task if it is still running
```JavaScript
function* watchLastAction(){
	yield takeLatest('ACTION', workerSagaToRun);
}
```

<br />


### Effect Creators
#### call
runs a function, if it returns a promise, pauses the saga until the promise is resolved. It is used when we need to get data asynchronously, and might need to do some stuff in between (like when you use fetch to make an API call). It takes two arguments - a callback, and an optional spread of additional arguments

#### put
tells the middleware to dispatch an action to the Redux store.

#### Others
fork, select, race, spawn, join, cancel

```JavaScript
function* effect(){
	let result = yield call(fnToRun, optionalArgsToPassToFn);
	yield put(actionCreators.actionToDispatch(result));
}
```

<br />



