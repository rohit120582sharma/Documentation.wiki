# Introduction
Components are the core building block of React apps. Actually, React really is just a library for creating components in its core.

A typical React app therefore could be depicted as a component tree - having one root component (`App`) and then an potentially infinite amount of nested child components.

Each component needs to return/render some JSX code - it defines which HTML code React should render to the real DOM in the end.


### References
* [Supported Events](https://reactjs.org/docs/events.html#supported-events)
***
<br />







# Types
When creating components, you have the choice between two different ways:

## Functional Component
Conceptually, components are like JavaScript functions. They accept arbitrary inputs (called `props`) and return React elements describing what should appear on the screen.

It accepts a single `props` (which stands for properties) object argument with data and returns a React element.

```JavaScript
import React from 'react';
const Welcome = (props) => {
	return (<h1>Hello, {props.name}</h1>);
}
export default Welcome;
```



## Class Component
Instead of function, ES6 class can be used to create component which have some advantages over Functional component.
* Component supports State Management via `state` property inherited by Component.
* Component supports References via `ref` attribute.
* Component gets `Lifecycle` hooks inherited by Component.
* Component accepts `props` in `constructor()` method as argument. Also it needs to call `super(props)` in constructor.
* Component also supports validating Props using third-party package `prop-types`.
* Component uses `render()` method which returns a JSX (React element).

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
***
<br />







# Features
## JSX
JSX is basically still just JavaScript with some extra functionality. With JSX, you can write code that looks very similar to HTML or XML, but you have the power of seamlessly mixing JavaScript methods and variables into your code. JSX is interpreted by a transpiler, such as Babel, and rendered to JavaScript code that the UI Framework (React, in this case) can understand.

Each JSX element is just syntactic sugar for calling `React.createElement(component, props, ...children)`. Code written with JSX will be converted to use `React.createElement()`. You will not typically invoke `React.createElement()` directly if you are using JSX.

React DOM uses camelCase property naming convention instead of HTML attribute names. For example, `tabindex` becomes `tabIndex` in JSX. The attribute `class` is also written as `className` since `class` is a reserved word in JavaScript.

### Specifying The React Element Type
The first part of a JSX tag determines the type of the React element.

When an element type starts with a lowercase letter, it refers to a built-in component like `<div>` or `<span>` and results in a string `'div'` or `'span'` passed to React.createElement. Types that start with a capital letter like `<Foo />` compile to `React.createElement(Foo)` and correspond to a component defined or imported in your JavaScript file.



## Props
Any data that is passed to a component as part of it’s creation is classed as `props`. The data flows from the top downwards, ie. from parent to child. The props are saved for reference throughout the life of the component but the component itself does not have the power to change them.

Changes in props trigger React to rerender your components and potentially update the DOM in the browser.

In JSX expressions that contain both an opening tag and a closing tag, the content between those tags is passed as a special prop: `props.children`.



## State
Any data that a component decides to store within itself is it’s `state`.

Only class-based components can define and use `state`. It is a property of the component class, you have to call it `state` though - the name is not optional. You can then access it via `this.state` in your class JSX code. You can of course pass the state down to functional components, but these then can't directly edit it.

Whenever `state` changes the component will re-render and reflect the new state. Every time a component’s `setState()` function is called, it performs the dual actions of both updating the state, and re-rendering the component.



## Events
The event handlers are triggered by an event in the bubbling phase. To register an event handler for the capture phase, append `Capture` to the event name; for example, instead of using `onClick`, you would use `onClickCapture` to handle the click event in the capture phase.
***
<br />







# Condition
Conditional rendering in React works the same way conditions work in JavaScript. Use JavaScript operators like `if` or the `conditional operator` to create elements representing the current state, and let React update the UI to match them.

```JavaScript
// Components
function UserGreeting(props) {
	return <h1>Welcome back!</h1>;
}
function GuestGreeting(props) {
	return <h1>Please sign up.</h1>;
}
function Greeting(props) {
	const isLoggedIn = props.isLoggedIn;
	if(isLoggedIn){
		return <UserGreeting />;
	}else{
		return <GuestGreeting />
	}
}

// Try changing to isLoggedIn={true}:
ReactDOM.render(<Greeting isLoggedIn={false} />, document.getElementById('root'));
```
***
<br />







# List
You can build collections of elements and include them in JSX using curly braces `{}`.

Keys help React identify which items have changed, are added, or are removed. Keys should be given to the elements inside the array to give the elements a stable identity.

The [shortid](https://www.npmjs.com/package/shortid) generates ‘short non-sequential url-friendly unique’ ids.

Below, we loop through the numbers array using the JavaScript `map()` function. We return an `<li>` element for each item. Finally, we assign the resulting array of elements to `listItems`:

```JavaScript
const numbers = [1, 2, 3, 4, 5];
const listItems = numbers.map((number) =>
	<li key={number.toString()}>{number}</li>
);

ReactDOM.render(<ul>{listItems}</ul>, document.getElementById('root'));
```
***
<br />







# State & Lifecycle - Creation
We can declare special methods on the component class to run some code when a component creates, mounts and unmounts:

## Creation phase
* **constructor(props)**
    * Do: call `super(props)` and setup `state`
    * Don't: cause side-effects
* **componentWillMount()**
    * Do: update `state`, last minute optimization
    * Don't: cause side-effects
* **render()**
    * Prepare & structure your JSX code
* **Render child components**
* **componentDidMount()**
    * Do: cause side-effects
    * Don't: update `state` (triggers re-render)



## Updating phase (triggered by Internal Change)
* **componentWillReceiveProps(nextProps)**
    * triggered by enternal change (Parent)
    * Do: sync `state` to `props`
    * Don't: cause side-effects
* **shouldComponentUpdate(nextProps, nextState)**
    * Do: decide whether to continue or not
    * Don't: cause side-effects
* **componentWillUpdate(nextProps, nextState)**
    * Do: sync `state` to `props`
    * Don't: cause side-effects
* **render()**
    * prepare & structure your JSX code
* **Update child component props**
* **componentDidUpdate()**
    * Do: cause side-effects
    * Don't: update `state` (triggers re-render)



## Removed phase
* **componentWillUnmount()**
    * It is one Lifecycle method which gets executed right before a Component is removed from the DOM.
***
<br />







# DOM updating strategy
In React, for every DOM object, there is a corresponding "virtual DOM object". A virtual DOM object has the same properties as a real DOM object.

When you render a JSX element, every single virtual DOM object gets updated.

Once the virtual DOM has updated, then React compares the virtual DOM with a virtual DOM snapshot that was taken right before the update.

By comparing the new virtual DOM with a pre-update version, React figures out exactly which virtual DOM objects have changed. This process is called **`diffing`**.

Once React knows which virtual DOM objects have changed, then React updates those objects, and only those objects, on the real DOM.

Changes on the real DOM cause the screen to change.


