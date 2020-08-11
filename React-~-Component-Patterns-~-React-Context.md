Context API is a way we can achieve state management within React. It allows us to pass data down the component tree without having to involve each intermediate i.e. no **prop-drilling**.

> Prop-drilling is the condition where you find yourself having to pass down props through components that don't use those props just to get them to the appropriate child components.

Context API is designed to share data that can be considered **“global”** for a tree of React components, such as the current _authenticated user_, _theme_, or preferred _language_.

We access this API using **React.createContext()**.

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




