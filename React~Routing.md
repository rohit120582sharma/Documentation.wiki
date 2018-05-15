# Introduction
An SPA might have multiple views (aka pages), and unlike the conventional multi-page apps, navigating through these views shouldn’t result in the entire page being reloaded.

Routing is the process of keeping the browser URL in sync with what’s being rendered on the page.

### References
* [https://reacttraining.com/react-router/web/guides/basic-components](https://reacttraining.com/react-router/web/guides/basic-components)
* [https://www.sitepoint.com/react-router-v4-complete-guide/](https://www.sitepoint.com/react-router-v4-complete-guide/)
* [https://github.com/ReactTraining/react-router/tree/master/packages/react-router-redux](https://github.com/ReactTraining/react-router/tree/master/packages/react-router-redux)
***
<br />







# Basic Setup
## Install package
The React Router library comprises three packages: `react-router`, `react-router-dom`, and `react-router-native`. `react-router` is the core package for the router, whereas the other two are environment specific. You should use `react-router-dom` if you’re building a website, and `react-router-native` if you’re on a mobile app development environment using React Native.

It’s a third-party library that’s widely popular for its design and simplicity.

```Console
npm install --save react-router-dom
```


## Core Building Blocks

There are three types of components in React Router: router components, route matching components, and navigation components. They are used to set up a basic route from the React Router API.
***
<br />







# Routers
At the core of every React Router application should be a router component. For web projects, `react-router-dom` provides `<BrowserRouter>` and `<HashRouter>` routers.

The `<BrowserRouter>` uses the HTML5 History API to keep track of your router history. Do use a `<BrowserRouter>` if you have a server that responds to requests.

Wrap the `<BrowserRouter>` component around the `App` component.

```JavaScript
/* -----------------------
index.js
----------------------- */
import { BrowserRouter } from 'react-router-dom';
ReactDOM.render((
	<BrowserRouter basename="/">
		<App/>
	</BrowserRouter>
), holder)
```
***
<br />







# Route Matching
There are two route matching components: `<Route>` and `<Switch>`.

## Route Component
The `<Route>` component is the most important component in React router. It renders some UI if the current location matches the route’s path. Ideally, a `<Route>` component should have a prop named path, and if the pathname is matched with the current location, it gets rendered.

The path is used to identify the portion of the URL that the router should match. It uses the Path-to-RegExp library to turn a path string into a regular expression. It will then be matched against the current location.

The `<Route>` has three props that you can you use to define what gets rendered: <Route component>, <Route render>, <Route children>

## Switch Component
When multiple `<Route>`s are used together, all the routes that match are rendered inclusively.

The <Switch> component is used to group <Route>s together. With `<Switch>`, only the first child `<Route>` that matches the location gets rendered.

```JavaScript
/* -----------------------
App.js
----------------------- */
import { Route, Switch } from 'react-router-dom';

<Switch>
	<Route exact path="/" exact={true} component={Home}/>
	<Route path="/category" component={Category}/>
	<Route path="/products" component={Products}/>
	<Route path="/products/:id" component={ProductDetail}/>

	{/* when none of the above match, <NoMatch> will be rendered */}
	<Route component={NoMatch}/>
</Switch>
```
***
<br />







# Navigation
## Template
There are three navigation components: `<Link>`, `<NavLink>`, and `<Redirect>`

### `Link`
> A `<Link>` component creates a link in the application. Wherever you render a `<Link>`, an anchor (`<a>`) will be rendered in your application’s HTML. However, using anchor links would result in a browser refresh, which we don’t want. So instead, we can use `<Link>` to navigate to a particular URL and have the view re-rendered without a browser refresh.

### `NavLink`
> The `<NavLink>` is a special type of `<Link>` that can style itself as “active” when its to prop matches the current location.

### `Redirect`
> Any time that you want to force navigation, you can render a `<Redirect>`. When a `<Redirect>` renders, it will navigate using its prop.

```JavaScript
/* -----------------------
Header.js
----------------------- */
import { Link, NavLink } from 'react-router-dom';

<Link to='/'>Home</Link>
<NavLink
	to={{
		pathname: '/react',
		hash: '#submit',
		search: '?querySubmit=true'
	}}
	activeClassName='hurray'>
		React
</NavLink>
```

```JavaScript
/* -----------------------
Child.js
----------------------- */
import { Redirect } from 'react-router-dom';

<Redirect to='/login'/>
```


## Programmatically
The `history` is a JavaScript library that lets you easily manage session history anywhere JavaScript runs. This object is provided by `this.props.history` object in React components. It provides a minimal API that lets you manage the history stack, navigate, confirm navigation, and persist state between sessions.

```JavaScript
navigateHandler = ()=>{
	this.props.history.push('/home');
}
```
***
<br />







# Getting route parameters
When a `<Route>` matches, it passes the `location`, `match`, and `history` objects to the rendered component as props.

```JavaScript
componentDidMount(){
	console.log(this.props.match);
	console.log(this.props.history);
	console.log(this.props.location);
}
```

### withRouter
It is a higher-order component. You can get access to the `history` object’s properties and the closest `<Route>'s match` via the `withRouter` higher-order component. It will pass updated `match`, `location`, and `history` props to the wrapped component whenever it renders.
```JavaScript
/* -----------------------
MyComponent.js
----------------------- */
import { withRouter } from 'react-router-dom';
export default withRouter(MyComponent)
```
***
<br />







# Route Change Events
```JavaScript
import React, { Component } from 'react';
import { withRouter } from 'react-router-dom';
class App extends Component {
	constructor(props) {
		super(props);

		//Here ya go
		this.props.history.listen((location, action) => {
			console.log("on route change");
		});
	}

	render() {
		return (
			<h1>App Component...</h1>
		);
	}
}
export default withRouter(App);
```
***
<br />







# Lazy Loading
First we need to configure Webpack to allow parsing `dynamic import`.
[https://github.com/rohit120582sharma/Documentation/wiki/Webpack#react-router-and-code-splitting](https://github.com/rohit120582sharma/Documentation/wiki/Webpack#react-router-and-code-splitting)

Then load the mapped component when particular route gets activated.

```JavaScript
/* -----------------------
asyncComponent.js
----------------------- */
import React, { Component } from 'react';

const asyncComponent = (importComponent)=>{
	return class extends Component {
		/* --------------------------
		State
		-------------------------- */
		state = {
			component: null
		};



		/* --------------------------
		Constructor & Life-cycle
		-------------------------- */
		componentDidMount(){
			importComponent()
				.then((cmd)=>{
					this.setState({
						component: cmd.default
					});
				})
				.catch((error)=>{
					Promise.reject(error);
				});
		}
		render(){
			const LoadedComponent = this.state.component;
			return (LoadedComponent ? <LoadedComponent {...this.props} /> : null);
		}
	}
}
export default asyncComponent;
```

```JavaScript
/* -----------------------
App.js
----------------------- */
import React, { Component } from 'react';
import { Route } from 'react-router-dom';
import asyncComponent from './hoc/asyncComponent';

const asyncPostsComponent = asyncComponent(()=>{
	return import('./posts/posts.component');
});

class AppComponent extends Component {
	render(){
		return (
			<div>
				<h1>Routing</h1>
				<Route path="/posts" exact component={asyncPostsComponent} />
			</div>
		);
	}
}
```
***
<br />







# Gaurds
Protected routes (routes that only certain users can access based on their authentication status or some set of criteria) are an important part of any web application.

```JavaScript
/* -----------------------
PrivateRoute.js
----------------------- */
import React from 'react';
import { Route, Redirect } from 'react-router-dom';

const PrivateRoute = ({ component: Component, ...rest }) => (
	<Route {...rest} render={(props) => (
	    fakeAuth.isAuthenticated === true
	      ? <Component {...props} />
	      : <Redirect to={{
	          pathname: '/login',
	          state: { from: props.location }
	        }} />
	  )} />
)

export default PrivateRoute;
```


```JavaScript
/* -----------------------
App.js
----------------------- */
import React, { Component } from 'react';
import { Switch, Route, Redirect } from 'react-router-dom';
import PrivateRoute from './PrivateRoute';
import Public from './Public';
import Protected from './Protected';

class App extends Component {
	render(){
		return (
			<Switch>
				<Route path="/public" component={Public} />
				<PrivateRoute path="/protected" component={Protected} />
			</Switch>
		);
	}
}
```
***
<br />







# Router Redux
## Installation
```Console
npm install --save history
npm install --save react-router-redux@next
```


## Usage
```JavaScript
import React from 'react';
import ReactDOM from 'react-dom';

import { createStore, combineReducers, applyMiddleware } from 'redux';
import { Provider } from 'react-redux';

import { Route } from 'react-router-dom';
import { ConnectedRouter, routerReducer, routerMiddleware, push } from 'react-router-redux';
import createHistory from 'history/createBrowserHistory';

// Create a history of your choosing (we're using a browser history in this case)
const history = createHistory()

// Build the middleware for intercepting and dispatching navigation actions
const middlewareRouter = routerMiddleware(history)

// Add the reducer to your store on the `router` key
// Also apply our middleware for navigating
const store = createStore(
	combineReducers({
		...reducers,
		router: routerReducer
	}),
	applyMiddleware(middlewareRouter)
)

// Now you can dispatch navigation actions from anywhere!
// store.dispatch(push('/foo'))

ReactDOM.render(
	<Provider store={store}>
		{ /* ConnectedRouter will use the store from Provider automatically */ }
		<ConnectedRouter history={history}>
			<div>
				<Route exact path="/" component={Home}/>
				<Route path="/about" component={About}/>
				<Route path="/topics" component={Topics}/>
			</div>
		</ConnectedRouter>
	</Provider>,
	document.getElementById('root')
);
```
***
<br />







# API
## BrowserRouter Component
It uses the HTML5 history API (pushState, replaceState and the popstate event) to keep your UI in sync with the URL.

It creates an instance object of history for our entire App component that keeps track of the current location (`history.location`) and also the previous locations in a stack. When the current location changes, the view is re-rendered and you get a sense of navigation.

The history object has methods used to navigate through the history stack by going back or forward a page.

* **basename: string** - The base URL for all locations. If your app is served from a sub-directory on your server, you’ll want to set this to the sub-directory. A properly formatted basename should have a leading slash, but no trailing slash.
* **forceRefresh: bool** - If true the router will use full page refreshes on page navigation. You probably only want this in browsers that don’t support the HTML5 history API.



## HashRouter Component
The `<HashRouter>`, on the other hand, uses the hash portion of the URL (`window.location.hash`) to remember things.

Do use a `<HashRouter>` if you are using a static file server.



## Link Component
Provides declarative, accessible navigation around your application.

* **to: string** - A string representation of the location to link to, created by concatenating the location’s pathname, search, and hash properties.
* **to: object** - An object that can have any of the following properties:
    * pathname: A string representing the path to link to.
    * search: A string representation of query parameters.
    * hash: A hash to put in the URL, e.g. `#a-hash`.
* **replace: bool** - When true, clicking the link will replace the current entry in the history stack instead of adding a new one.



## NavLink Component
A special version of the <Link> that will add styling attributes to the rendered element when it matches the current URL.

* **activeClassName: string** - The class to give the element when it is active. The default given class is `active`. This will be joined with the className prop.
* **activeStyle: object** - The styles to apply to the element when it is active.
* **exact: bool** - When true, the active class/style will only be applied if the location is matched exactly.
* **isActive: func** - A function to add extra logic for determining whether the link is active. This should be used if you want to do more than verify that the link’s pathname matches the current URL’s pathname.



## Redirect Component
Rendering a `<Redirect>` will navigate to a new location. The new location will override the current location in the history stack, like server-side redirects (HTTP 3xx) do.

* **to: string / to: object**
* **exact: bool**
* **strict: bool**



## Route Component
Its most basic responsibility is to render some UI when a location matches the route’s path.

* There are 3 ways to render something with a `<Route>`. Each is useful in different circumstances. You should use only one of these props on a given `<Route>`.
    * **component** - A React component to render only when the location matches. It will be rendered with `route props`. When you use component (instead of render or children, below) the router uses `React.createElement` to create a new `React element` from the given component. This results in the existing component unmounting and the new component mounting instead of just updating the existing component.
    * **render** - This expects a function that returns a JSX when the location matches the route’s path. This allows for convenient inline rendering and wrapping without the undesired remounting explained above.
    * **children** - It is similar to render. However, children gets rendered regardless of whether the path is matched with the location or not.
* **path: string** - Any valid URL path that path-to-regexp understands. Routes without a path always match.
* **exact: bool** - When true, will only match if the path matches the location.pathname exactly.
* **sensitive: bool** - When true, will match if the path is case sensitive.
* **strict: bool** - When true, a path that has a trailing slash will only match a location.pathname with a trailing slash. This has no effect when there are additional URL segments in the location.pathname.
```JavaScript
# Path		location.pathname	matches
# /one/		/one				no
# /one/		/one/				yes
# /one/		/one/two			yes
```



## history
* **push(path, [state])** - (function) Pushes a new entry onto the history stack
* **go(n)** - (function) Moves the pointer in the history stack by n entries
* **goBack()** - (function) Equivalent to go(-1)
* **goForward()** - (function) Equivalent to go(1)



## match
A match object contains information about how a <Route path> matched the URL. match objects contain the following properties:

* **params** - (object) Key/value pairs parsed from the URL corresponding to the dynamic segments of the path
* **isExact** - (boolean) true if the entire URL was matched (no trailing characters)
* **path** - (string) The path pattern used to match. Useful for building nested `<Route>s`
* **url** - (string) The matched portion of the URL. Useful for building nested `<Link>s`
