# Webpack
## Hot Module Replacement
Hot Module Replacement (HMR) exchanges, adds, or removes modules while an application is running, without a full reload. This can significantly speed up development in a few ways:

* Retain application state which is lost during a full reload.
* Save valuable development time by only updating what's changed.
* Tweak styling faster -- almost comparable to changing styles in the browser's debugger.



### Setup
Go to project root directory and run
```Console
npm run eject
```

Install React Hot Loader
```Console
npm install --save-dev react-hot-loader
```

In `config/webpack.config.dev.js`, add `'react-hot-loader/babel'` to Babel loader configuration. The loader should now look like:
```JavaScript
{
	test: /\.(js|jsx)$/,
	include: paths.appSrc,
	loader: require.resolve('babel-loader'),
	options: {
		// This is a feature of `babel-loader` for Webpack (not Babel itself).
		// It enables caching results in ./node_modules/.cache/babel-loader/
		// directory for faster rebuilds.
		cacheDirectory: true,
		plugins: ['react-hot-loader/babel'],
	},
}
```

Mark your App (`src/index.js`) as hot-exported:
```JavaScript
// ./containers/App.js
import React from 'react'
import { hot } from 'react-hot-loader'

const App = () => <div>Hello World!</div>

export default hot(module)(App)
```
***
<br />







# Tools
## React Dev Tool
React Developer Tools lets you inspect the React component hierarchy, including component props and state.


## Redux Dev Tool
A live-editing time travel environment for `Redux`.

### Features
* Lets you inspect every state and action payload
* Lets you go back in time by “cancelling” actions
* If you change the reducer code, each “staged” action will be re-evaluated
* If the reducers throw, you will see during which action this happened, and what the error was
* With `persistState()` store enhancer, you can persist debug sessions across page reloads

```JavaScript
import { createStore, combineReducers, applyMiddleware, compose } from 'redux';

// Create Enhancers
let composeEnhancers = compose;
/* eslint-disable no-underscore-dangle */
if(process.env.NODE_ENV === 'development' && window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__){
	composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__;
}
/* eslint-enable */

// Create store
const store = createStore(rootReducer, composeEnhancers(applyMiddleware(sagaMiddleware)));
```
