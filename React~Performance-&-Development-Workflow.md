# Code Splitting / Lazy Loading
Instead of downloading the entire app before users can use it, code splitting allows you to split your code into small chunks which you can then load on demand.

It is also referred as `lazy loading`. So lazy loading is a great way to optimize your site, and it does that by splitting your code at logical breakpoints, and then loading it once the user has done something that requires, or will require, a new block of code. This speeds up the initial load of the application and lightens its overall weight as some blocks may never even be loaded.

The project setup supports code splitting via `dynamic import()`. The `import()` function-like form takes the module name as an argument and returns a Promise which always resolves to the namespace object of the module.

**It can be implemented with following patterns:**
* Higher Order Components
* Cache resolved modules in the store
* Cache resolved modules as a static
* Wrappers lazy load children in parallel

**Where should I use it?**
* Route level splitting
* Component level splitting


```JavaScript
// LazyLoad.js
import React, { Component } from 'react';

class LazyLoad extends Component {
	let state = {
		AsyncComponent: null
	}

	componentDidMount(){
		this.props
			.loadComponent()
			.then((module)=>{
				this.setState((prevState, prevProps)=>{
					return {
						AsyncComponent: module.default
					};
				});
			});
	}
	render(){
		const {AsyncComponent} = this.state;
		const {loader, ...childProps} = this.props;

		if(AsyncComponent){
			return (<AsyncComponent {...childProps} />);
		}
		if(loader){
			const Loader = loader;
			return (<Loader />);
		}
		return null;
	}
}
export default LazyLoad;
```

```JavaScript
// App.js
import React, { Component } from 'react';
import LazyLoad from './LazyLoad';
import Loader from './Loader';

class App extends Component {
	render(){
		return (
			<LazyLoad
				loadComponent={
					() => import('./someFile.js')
				}
				loader = {Loader} />
		);
	}
}
export default App;
```
***
<br />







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
## Redux Dev Tool
## jsprettier
## sublimelinter
