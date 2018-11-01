# PureComponent
`React.PureComponent` is similar to `React.Component`. The difference between them is that `React.Component` doesn’t implement `shouldComponentUpdate()`, but `React.PureComponent` implements it with a shallow prop and state comparison.
***
<br />







# HOC (High Order Component)
A higher-order component is a function that takes a component and returns a new component.

A HOCs add features to a component. It doesn’t modify the input component, nor does it use inheritance to copy its behavior. Rather, a HOC composes the original component by wrapping it in a container component. A HOC is a pure function with zero side-effects.

When we want an abstraction that allows us to define this logic in a single place and share it across many components. This is where higher-order components excel.

You may have noticed similarities between HOCs and a pattern called container components. Container components are part of a strategy of separating responsibility between high-level and low-level concerns. Containers manage things like subscriptions and state, and pass props to components that handle things like rendering UI. HOCs use containers as part of their implementation. You can think of HOCs as parameterized container component definitions.

```JavaScript
function logProps(WrappedComponent) {
	return class extends React.Component {
		componentWillReceiveProps(nextProps) {
			console.log('Current props: ', this.props);
			console.log('Next props: ', nextProps);
		}
		render() {
			// Wraps the input component in a container, without mutating it. Good!
			return <WrappedComponent {...this.props} />;
		}
	}
}
```

The `connect` is a function that returns another function. In other words, connect is a higher-order function that returns a higher-order component! The returned function is a HOC, which returns a component that is connected to the Redux store
```JavaScript
const enhance = connect(commentListSelector, commentListActions);
const ConnectedComment = enhance(CommentList);
```

***
<br />







# Fragments
A common pattern in React is for a component to return multiple elements. Fragments let you group a list of children without adding extra nodes to the DOM.

```JavaScript
import { Fragment } from 'react';
render() {
	return (
		<Fragment>
			<ChildA />
			<ChildB />
			<ChildC />
		</Fragment>
	);
}
```
***
<br />







# Portal
Portals provide a first-class way to render children into a DOM node that exists outside the DOM hierarchy of the parent component.

Normally, when you return an element from a component’s render method, it’s mounted into the DOM as a child of the nearest parent node. However, sometimes it’s useful to insert a child into a different location in the DOM.

```JavaScript
ReactDOM.createPortal(child, container)
```

The first argument (child) is any renderable React child, such as an element, string, or fragment. The second argument (container) is a DOM element.

A typical use case for portals is when a parent component has an `overflow: hidden` or` z-index` style, but you need the child to visually “break out” of its container. For example, dialogs, hovercards, and tooltips.

Even though a portal can be anywhere in the DOM tree, it behaves like a normal React child in every other way. Features like context work exactly the same regardless of whether the child is a portal, as the portal still exists in the React tree regardless of position in the DOM tree.

This includes event bubbling. An event fired from inside a portal will propagate to ancestors in the containing React tree, even if those elements are not ancestors in the DOM tree.

```HTML
/* Html : index.html */
<body>
	<h1 id="colorHeading">Colorizer</h1>
	<div id="container"></div>
</body>
```

```JavaScript
/* Component : ColorParent.js */
return (
	<div className="colorArea">
		<div style={squareStyle} className="colorSquare"></div>
		<form onSubmit={this.setNewColor}>
			<input
				onChange={this.colorValue}
				ref={
					function(el){
						self._input = el;
					}
				}
				placeholder="Enter a color value"
			/>
			<button type="submit">go</button>
		</form>
		<ColorLabel color={this.state.bgColor}/>
	</div>
);
```

```JavaScript
/* Component : ColorLabel.js */
var heading = document.querySelector("#colorHeading");

class ColorLabel extends React.Component {
	render() {
		return ReactDOM.createPortal(
			": " + this.props.color,
			heading
		);
	}
}
```
***
<br />







# Using References (`ref`)
`Refs` provide a way to access DOM nodes or React elements created in the render method.

In the typical React dataflow, `props` are the only way that parent components interact with their children. To modify a child, you re-render it with new props. However, there are a few cases where you need to imperatively modify a child outside of the typical dataflow. The child could be an instance of a React component, or it could be a DOM element. For both of these cases, React provides an escape hatch.

Refs are created using `React.createRef()` and attached to React elements via the `ref` attribute. Refs are commonly assigned to an instance property when a component is constructed so they can be referenced throughout the component.

You may not use the `ref` attribute on functional components because they don’t have instances.

```JavaScript
import React, { Component } from 'react';

class AutoFocusTextInput extends Component {
	constructor(props){
		super(props);
		this.componentRef = React.createRef();
	}
	componentDidMount() {
		this.componentRef.focusTextInput();
	}
	render() {
		return (
			<CustomTextInput ref={this.componentRef} />
		);
	}
}
```

```JavaScript
import React, { Component } from 'react';

class CustomTextInput extends Component {
	constructor(props){
		super(props);
		this.textInput = React.createRef();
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
					ref={this.textInput} />
				<input
					type="button"
					value="Focus the text input"
					onClick={this.focusTextInput} />
			</div>
		);
	}
}
```
***
<br />







# Context
Context provides a way to pass data through the component tree without having to pass props down manually at every level.

In a typical React application, data is passed top-down (parent to child) via `props`, but this can be cumbersome for certain types of props (e.g. locale preference, UI theme) that are required by many components within an application. `Context` provides a way to share values like this between components without having to explicitly pass a prop through every level of the tree.

Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language.


### Provider
A React component that allows Consumers to subscribe to context changes.

Accepts a `value` prop to be passed to Consumers that are descendants of this Provider. One Provider can be connected to many Consumers.


### Consumer
A React component that subscribes to context changes.

Requires a function as a child. The function receives the current context value and returns a React node.

All Consumers are re-rendered whenever the Provider value changes. Changes are determined by comparing the new and old values using the same algorithm as `Object.is`.


```JavaScript
// Create a context for the theme (with "light" as the default).
const ThemeContext = React.createContext('light');

class App extends Component {
	render(){
		return (
			<ThemeContext.Provider value="dark">
				<Toolbar />
			</ThemeContext.Provider>
		);
	}
}

// A component in the middle doesn't have to pass the theme down explicitly anymore.
function Toolbar(props) {
	return (
		<div>
			<ThemedButton />
		</div>
	);
}

// Use a Consumer to read the current theme context.
// React will find the closest theme Provider above and use its value.
function ThemedButton(props) {
	return (
		<ThemeContext.Consumer>
			{(theme)=>{
				return (
					<Button {...props} theme={theme} />
				);
			}}
		</ThemeContext.Consumer>
	);
}
```



