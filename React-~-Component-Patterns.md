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







# Render Prop
Components are the primary unit of code reuse in React, but it’s not always obvious how to share the state or behaviour that one component encapsulates to other components that need that same state.

The render prop pattern is a way to share functionality between components without repeating code. It is simply a prop whose value is a function which returns elements that will be used in `render()`.

It is one of the advanced patterns in React (next to higher-order components). The components which implement this pattern could be called render prop components.

The render prop pattern can be used to add flexibility into your app, making it much more resilient to change. It enhances React’s patterns for compositions. Rather than using the children directly to render them, you call it as function, because the children are passed as function to the wrapper component in the first place.

It’s important to remember that just because the pattern is called **RP** you don’t have to use a prop named `render` to use this pattern. In fact, any prop that is a function that a component uses to dynamically determine what to render is technically a **RP**.

```JavaScript
const App = () => (
    <Amount>
        {amount => (
            <div>
                <Pound amount={amount} />
                <Euro amount={amount} />
            </div>
        )}
    </Amount>
);

class Amount extends Component {
    constructor(props) {
        super(props);
        this.state = {
            amount: 0,
        };
    }

    onIncrement = () => {
        this.setState(state => ({ amount: state.amount + 1 }));
    };

    onDecrement = () => {
        this.setState(state => ({ amount: state.amount - 1 }));
    };

    render() {
        return (
            <div>
                <span>US Dollar: {this.state.amount} </span>

                <button type="button" onClick={this.onIncrement}>+</button>
                <button type="button" onClick={this.onDecrement}>-</button>

                {this.props.children(this.state.amount)}
            </div>
        );
    }
}
```

**Dependency Injection (DI):** The basic idea is, you remove hard-coded identifier from your code. For example, a function could use another function to do something, but it could also get a function reference passed into it that does something.

The render prop is like a natural extension of this principle to logic. You can add new elements into the **RPs** to simply change what is displayed, for example change tables to Graphs etc.

***
<br />







# Context API
Context API is a way we can achieve state management within React. It allows us to pass data down the component tree without having to involve each intermediate i.e. no **prop-drilling**.

> Prop-drilling is the condition where you find yourself having to pass down props through components that don't use those props just to get them to the appropriate child components.

Context API is designed to share data that can be considered **“global”** for a tree of React components, such as the current _authenticated user_, _theme_, or preferred _language_.

We access this API using `React.createContext()`.

```JavaScript
// Create a context for the theme with the default value
const ThemeContext = React.createContext({
	background: "blue"
});
```

Calling this factory function returns an object that has two components:

### Provider
This component provides data to all components in the subtree.

```JavaScript
class App extends Component {
	render(){
		return (
			<ThemeContext.Provider value={{background:'black'}}>
				<Toolbar />
			</ThemeContext.Provider>
		);
	}
}
```

### Consumer
This component consumes/utilizes data passed in by the provider.

The consumer uses render props API which means it requires a function as a child. The function receives the current context value and returns a React node.

All Consumers are re-rendered whenever the Provider value changes. Changes are determined by comparing the new and old values using the same algorithm as `Object.is`.


```JavaScript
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
			{(context)=>{
				return (
					<div style={{background: context.background}}>
						<Button {...props} />
					</div>
				);
			}}
		</ThemeContext.Consumer>
	);
}
```

***
<br />




