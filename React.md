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




+ Testing
	+ Introduction
		+ References
			+ https://facebook.github.io/jest/docs/en/api.html
			+ https://facebook.github.io/jest/docs/en/expect.html

	+ Getting started
		+ Dependencies
			+ we're going to be using a few different libraries, we'll need to install them before we can use them.
			+ jest/jest-cli
				+ Jest is the official testing framework released by Facebook and is a fantastic testing framework for testing React applications. It is incredibly fast, provides sandboxed testing environments, support for snapshot testing, and more.
			+ enzyme
				+ Enzyme, a JavaScript testing library is a bit easier to work with and provides really nice methods for traversing/manipulating `React's virtual DOM output`.
				+ Rather than testing the complete component tree with Enzyme, we can test just the output of the component. Any of the `component's` children will not be rendered. This is called `shallow rendering`.
			+ redux-mock-store
				+ The redux-mock-store library allows us to easily make a redux store for testing. We will use it to test our action creators, middleware, and our reducers.

			```Console
			npm install --save enzyme
			npm install --save enzyme-adapter-react-16
			npm install --save sinon
			npm install --save redux-mock-store
			```

	+ Writing tests
		+ Jest
			+ Suits
				+ Jest provides a few methods we'll use quite a bit. Both of the following methods accept two arguments, the first being a description string and the second a function to execute:
				+ describe() - It provides a way for us to group our tests together in logical bundles.
				+ it() - It is where we will set our expectations.
			+ Expectations
				+ Jest provides a few global commands in our tests by default. One of those is the expect() command. The expect() command has a few expectations which we can call on it:
					+ toBeTruthy()
					+ toBeFalsy()
					+ toBeCalled()
					+ etc.
		+ Enzyme
			+ shallow() / mount()
				+ The `shallow()` rendering function only renders the component we're testing specifically and it won't render child elements. Instead we'll have to `mount()` the component as the child Header won't be available in the jsdom otherwise.
			+ find()
				+ Pass it a selector and it will return a `ShallowWrapper` instance that wraps the found nodes. This function can take a string, function, or an object.
			+ simulate()
				+ Use this method to simulate a click on the element

	+ Coverage Reporting
		+ Run `npm test -- --coverage` (note extra `--` in the middle) to include a coverage report
		+ `open coverage/lcov-report/index.html`



+ Tools
	+ React Dev Tool
	+ Redux Dev Tool
	+ jsprettier
	+ sublimelinter
</pre>