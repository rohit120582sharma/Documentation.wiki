+ Introduction
	+ An SPA might have multiple views (aka pages), and unlike the conventional multi-page apps, navigating through these views shouldn’t result in the entire page being reloaded.
	+ Routing is the process of keeping the browser URL in sync with what’s being rendered on the page.

	+ References
		+ https://reacttraining.com/react-router/web/guides/basic-components
		+ https://www.sitepoint.com/react-router-v4-complete-guide/

+ Install
	+ The React Router library comprises three packages: `react-router`, `react-router-dom`, and `react-router-native`. `react-router` is the core package for the router, whereas the other two are environment specific. You should use `react-router-dom` if you’re building a website, and `react-router-native` if you’re on a mobile app development environment using React Native.
	+ It’s a third-party library that’s widely popular for its design and simplicity.

		```
		npm install --save react-router-dom
		```

+ Basic Components and Setup
	+ There are three types of components in React Router: router components, route matching components, and navigation components. They are used to set up a basic route from the React Router API.

	+ Routers
		+ At the core of every React Router application should be a router component. For web projects, `react-router-dom` provides `<BrowserRouter>` and `<HashRouter>` routers.
		+ <BrowserRouter> Component
			+ Wrap the <BrowserRouter> component around the App component.
			+ The `<BrowserRouter>` uses the HTML5 History API to keep track of your router history. Do use a `<BrowserRouter>` if you have a server that responds to requests.
			+ It creates an instance object of history for our entire App component that keeps track of the current location (`history.location`) and also the previous locations in a stack. When the current location changes, the view is re-rendered and you get a sense of navigation.
			+ The history object has methods used to navigate through the history stack by going back or forward a page.
		+ <HashRouter> Component
			+ The `<HashRouter>`, on the other hand, uses the hash portion of the URL (`window.location.hash`) to remember things.
			+ Do use a `<HashRouter>` if you are using a static file server.

		+ history
			+ `history` is a JavaScript library that lets you easily manage session history anywhere JavaScript runs. history provides a minimal API that lets you manage the history stack, navigate, confirm navigation, and persist state between sessions.

		index.js
		```
		import { BrowserRouter } from 'react-router-dom';
		ReactDOM.render((
			<BrowserRouter basename="/">
				<App/>
			</BrowserRouter>
		), holder)
		```

	+ Route Matching
		+ There are two route matching components: `<Route>` and `<Switch>`.
		+ <Route> Component
			+ The `<Route>` component is the most important component in React router. It renders some UI if the current location matches the route’s path. Ideally, a `<Route>` component should have a prop named path, and if the pathname is matched with the current location, it gets rendered.
			+ Path and match
				+ The path is used to identify the portion of the URL that the router should match. It uses the Path-to-RegExp library to turn a path string into a regular expression. It will then be matched against the current location.
			+ The `<Route>` has three props that you can you use to define what gets rendered:
				+ component - When the URL is matched, the router creates a React element from the given component using React.createElement.
				+ render - This expects a function that returns a React element when the location matches the route’s path.
				+ children - It is similar to render. However, children gets rendered regardless of whether the path is matched with the location or not.
		+ <Switch> Component
			+ When multiple `<Route>`s are used together, all the routes that match are rendered inclusively.
			+ The <Switch> component is used to group <Route>s together. With `<Switch>`, only the first child `<Route>` that matches the location gets rendered.

		App.js
		```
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

	+ Navigation
		+ There are three navigation components: `<Link>`, `<NavLink>`, and `<Redirect>`
		+ <Link> Component
			+ A `<Link>` component creates a link in the application. Wherever you render a `<Link>`, an anchor (`<a>`) will be rendered in your application’s HTML. However, using anchor links would result in a browser refresh, which we don’t want. So instead, we can use `<Link>` to navigate to a particular URL and have the view re-rendered without a browser refresh.
		+ <NavLink> Component
			+ The `<NavLink>` is a special type of `<Link>` that can style itself as “active” when its to prop matches the current location.
		+ <Redirect> Component
			+ Any time that you want to force navigation, you can render a `<Redirect>`. When a `<Redirect>` renders, it will navigate using its prop.

			Header.js
			```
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

			Child.js
			```
			import { Redirect } from 'react-router-dom';
			
			<Redirect to='/login'/>
			```

		+ Absolute/Relative path
		+ Programmatically
			+ this.props.history

+ Extracting route parameters (params, query string, hash)
	+ this.props.location / this.props.match
	+ High Order Component
	```
	import { withRouter } from 'react-router-dom';
	```
+ Lazy Loading
+ Gaurds