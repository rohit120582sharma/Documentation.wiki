_**Redux-saga**_ is a redux _**middleware**_ library, that is designed to make handling _**side effects**_ (i.e. asynchronous things like data fetching and impure things like accessing the browser cache) in your redux app nice and simple. It achieves this by leveraging an _**ES6**_ feature called _**Generators**_, allowing us to write asynchronous code that looks synchronous, and is very easy to test.

_**Redux-Saga**_ forms a wrapper around _**generators**_ that simplify managing promises.

A saga is like a separate thread in your application that is solely responsible for _**side effects**_ and it can handle all the normal Redux _**actions**_ and it can dispatch Redux _**actions**_ as well.

<br />


### Watchers & Workers
The main saga file is usually split into two different classes of sagas: _**workers**_ & _**watchers**_.

_**Watcher**_ saga's see every _**action**_ that is dispatched to the redux _**store**_, if it matches the action they are told to handle, they assign it to their _**worker**_ saga.

<br />


### Workflow steps
* An event takes place — e.g. user does something (clicks a button) or an update occurs (like _**componentDidMount**_)
* Based on the event, an _**action**_ is dispatched, likely through a function declared in _**mapDispatchToProps**_
* A _**watcherSaga**_ sees the _**action**_ and triggers a _**workerSaga**_. Use saga helpers to watch for actions differently.
* While the saga is starting, the _**action**_ also hits a _**reducer**_ and updates some piece of _**state**_ to indicate that the saga has begun and is in process
* The _**workerSaga**_ performs some side-effect operation
* Based on the result of the _**workerSaga‘s**_ operation, it dispatches an _**action**_ to indicate that result. If successful (_**API_CALL_SUCCESS**_), you might include a payload in the action. If an error (_**API_CALL_FAILURE**_), you might send along an _**error**_ object for more details on what went wrong.
* The _**reducer**_ handles the success or failure _**action**_ from the _**workerSaga**_ and updates the Store accordingly with any new data, as well as sets the “in process” indicator to false.

> Throughout this process, you can use the updates to Redux _**state**_ flowing through to _**props**_ to keep your user informed of the process and progress thereof.

<br />


### References
* [https://redux-saga.js.org/](https://redux-saga.js.org/)
* [https://redux-saga.js.org/docs/api/](https://redux-saga.js.org/docs/api/)
* [https://redux-saga.js.org/docs/ExternalResources.html](https://redux-saga.js.org/docs/ExternalResources.html)

***
<br />







## Install and Configure
If you want to include _**redux-saga**_ as part of your project’s, you can do so using _**npm**_:

```Console
npm install --save redux-saga
```

Then add the middleware to your _**Redux store**_:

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

Then create a Saga that watches for actions and triggers an API call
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


/**
 * Starts workerFetchUser on each dispatched "USER_FETCH_REQUESTED" action.
 * Allows concurrent fetches of user.
 */
function* watchFetchUser() {
	yield takeEvery('USER_FETCH_REQUESTED', workerFetchUser);
}

/**
 * Alternatively you may use takeLatest.
 * 
 * Does not allow concurrent fetches of user.
 * If "USER_FETCH_REQUESTED" gets dispatched while a fetch is already pending, that pending fetch is cancelled and only the latest one will be run.
 */
function* watchFetchUser() {
	yield takeLatest('USER_FETCH_REQUESTED', workerFetchUser);
}


export default watchFetchUser;
```

***
<br />







## Effects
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



