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