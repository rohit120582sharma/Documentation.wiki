# HOC (High Order Component)
A higher-order component in React is a pattern used to share common functionality between components without repeating code. A HOC component is a function that takes a component as an argument and returns a new component. It transforms a component into another component and adds additional data or functionality.

When we want an abstraction that allows us to define this logic in a single place and share it across many components. This is where higher-order components excel.

A HOC is a pure function with no side-effects. It doesn’t modify the input component. Rather, a HOC composes the original component by wrapping it in a container component. You can think of HOCs as parameterized container component definitions.

Do not use HOC’s in the render method of a component. Access the HOC outside the component definition.

Two HOC’s implementations that you may be familiar with in the React ecosystem are `connect` from Redux and `withRouter` from React Router.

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

***
<br />




