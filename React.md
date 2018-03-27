<pre>
+ Project and Workflow setup



+ Bootstrap the applyplication



+ Folders & Files Structure



+ Rendering Components



+ Component
	+ Introduction
		+ Components let you split the UI into independent, reusable pieces, and think about each piece in isolation.
		+ Rendering (Root Component)

	+ Features
		+ JSX
			+ Introduction
			+ Restrictions
				+ Use `className` instead of `class` to apply class on elements
				+ Return one conatiner element only
		+ Props (Input)
			+ Passing property (Attribute/Property binding)
			+ Passing method reference
			+ Data-binding for dynamic content
			+ `children` property in `props` object
		+ State
			+ Class-based component's property
			+ Setting `state`
			+ Manipulating `state` using `setState()` method from Component class
		+ Events (Output)
			+ Event binding
			+ https://reactjs.org/docs/events.html#supported-events
		+ Two-Way binding
	
	+ Create Component
		+ Functional Component
			+ Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called `props`) and return React elements describing what should appear on the screen.
			+ It accepts a single `props` (which stands for properties) object argument with data and returns a React element.

				```JavaScript
				import React from 'react';
				const Welcome = (props) => {
					return (<h1>Hello, {props.name}</h1>);
				}
				export default Welcome;
				```

		+ Class Component
			+ Instead of function, ES6 class can be used to create component which have some advantages over Functional component
			+ Component supports State Management via `state` property inherited by Component
			+ Component supports References via `ref` attribute
			+ Component accepts `props` in `constructor()` method as argument. Also it needs to call `super(props)` in constructor.
			+ Component also supports validating Props using third-party package `prop-types`.
			+ Component gets Lifecycle hooks inherited by Component
			+ Component uses `render()` method which returns a JSX (React element)

				```JavaScript
				import React, { Component } from 'react';

				class Welcome extends Component {
					state = {
						toggleShow: true
					};

					constructor(props){
						super(props)
					}
					toggleHandler=()=>{
						this.setState((prevState)=>{
							return {
								toggleShow: !prevState.toggleShow
							};
						});
					}
					render(){
						let toggleJSX = null;
						if(this.state.toggleShow){
							toggleJSX = <p>toggleShow: {this.state.toggleShow}</p>
						}

						return (
							<h1>Hello, {this.props.name}</h1>
							{toggleJSX}
							<br />
							<button onClick={this.}>Toggle</button>
						);
					}
				}
				export default Welcome;
				```

	+ Condition and List
		+ Need to use `key` property on every item created in a loop

	+ Communication

	+ Styling
		+ Radium
		+ CSS Module

	+ State & Lifecycle - Creation
		+ We can declare special methods on the component class to run some code when a component creates, mounts and unmounts:
		+ Creation phase
			+ constructor(props)
			+ componentWillMount()
			+ render()
			+ Create child component
			+ componentDidMount()
		+ Updating phase
			+ componentWillReceiveProps(nextProps)
			+ shouldComponentUpdate(nextProps, nextState)
			+ componentWillUpdate(nextProps, nextState)
			+ render()
			+ Update child component props
			+ componentDidUpdate()
		+ Removed phase
			+ `componentWillUnmount()` is one Lifecycle method which gets executed right before a Component is removed from the DOM.

	+ DOM updating strategy

	+ Advance Features
		+ PureComponent
		+ HoC (High Order Component)
		+ Validating Props via PropTypes and DefaultProps
		+ Using References (`ref`)
			+ In the typical React dataflow, `props` are the only way that parent components interact with their children. To modify a child, you re-render it with new props. However, there are a few cases where you need to imperatively modify a child outside of the typical dataflow. The child could be an instance of a React component, or it could be a DOM element. For both of these cases, React provides an escape hatch.
			+ React supports a special attribute that you can attach to any component.
			+ The `ref` attribute takes a callback function.
			+ When the `ref` attribute is used on an HTML element, the `ref` callback receives the underlying DOM element as its argument.
			+ React will call the `ref` callback with the DOM element when the component mounts, and call it with null when it unmounts. `ref` callbacks are invoked before `componentDidMount` or `componentDidUpdate` lifecycle hooks.
			+ Using the `ref` callback just to set a property on the class is a common pattern for accessing DOM elements.
			+ You may not use the `ref` attribute on functional components because they don’t have instances.

				```JavaScript
				import React, { Component } from 'react';

				class AutoFocusTextInput extends Component {
					componentDidMount() {
						this.textInput.focusTextInput();
					}
					render() {
						return (
							<CustomTextInput
								ref={(input) => { this.textInput = input; }} />
						);
					}
				}
				```

				```JavaScript
				import React, { Component } from 'react';

				class CustomTextInput extends Component {
					constructor(props){
						super(props);
					}
					focusTextInput(){
						// Explicitly focus the text input using the raw DOM API
						this.textInput.focus();
					}
					render(){
						// Use the `ref` callback to store a reference to the text input DOM
						// element in an instance field (for example, this.textInput).
						return (
							<div>
								<input
									type="text"
									ref={(input) => { this.textInput = input; }} />
								<input
									type="button"
									value="Focus the text input"
									onClick={this.focusTextInput} />
							</div>
						);
					}
				}
				```



+ Debugging
	+ React Developer Tool
		+ Image

	+ ErrorBoundry Component
		+ Introduction
			+ A JavaScript error in a part of the UI shouldn’t break the whole app. To solve this problem for React users, React 16 introduces a new concept of an “error boundary”.
			+ Error boundaries are React components that catch JavaScript errors anywhere in their child component tree, log those errors, and display a fallback UI instead of the component tree that crashed. Error boundaries catch errors during rendering, in lifecycle methods, and in constructors of the whole tree below them.
			+ A class component becomes an error boundary if it defines a new lifecycle method called `componentDidCatch(error, info)`.
			+ The `componentDidCatch()` method works like a JavaScript `catch {}` block, but for components.

				```JavaScript
				import React, { Component } from 'react';
				...
				class ErrorBoundary extends Component {
					state = {
						hasError: false
					};

					constructor(props){
						super(props);
					}
					componentDidCatch(error, info){
						this.setState({
							hasError: true
						});
					}
					render(){
						if(this.state.hasError){
							// You can render any custom fallback UI
							return <h1>Something went wrong.</h1>;
						}
						return this.props.children;
					}
				}
				```

				```HTML
				<ErrorBoundary>
					<MyWidget />
				</ErrorBoundary>
				```



+ Http / Ajax
	+ Install
	+ Setup
	+ API
	+ Configuration
	+ Interceptors



+ Routing
	+ Install
		`npm install --save react-router-dom`
	+ Setup
		`import { BrowserRouter } from 'react-router-dom'`
	+ Configuration & Loading component / render JSX
		+ Route mapping
			```
			import { Route, Switch } from 'react-router-dom';
			...
			<Switch>
				<Route path="/" exact component={Posts} />
				<Route path="/posts/:id" exact component={FullPost} />
			</Switch>
			```
		+ Redirection
			```
			import { Redirect } from 'react-router-dom';
			...
			<Redirect from="/" to="/posts" />
			```
	+ Navigation
		+ Template
			+ <Link to="/">Home</Link>
			+ <NavLink
				exact
				to={{
					pathname: `/posts/${id}`,
					hash: '#submit',
					search: '?querySubmit=true'
				}}>Home</NavLink>
		+ Programmatically
			+ this.props.history.push('/');
		+ Absolute/Relative path
	+ Extracting route parameters (params, query string, hash)
		+ High Order Component
			```
			import { withRouter } from 'react-router-dom';
			```
		+ this.props.location.params
		+ this.props.match.hash
		+ this.props.match.search
	+ Lazy Loading
	+ Gaurd



+ Third-Party Libraries
	+ PropTypes for strict type checking
		```
		npm install prop-types --save
		```
	+ Flow / TypeScript for strict type checking
	+ Radium for restricted styling
		```
		npm install radium --save
		```
</pre>