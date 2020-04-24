Hooks are special functions that let you “hook into” React **state** and **lifecycle** features from function components.

**React Hooks** can only be used from inside **Functional Components** or **other hooks**.

The real purpose of Hooks system is to make it easy to share the logic between components.

Hooks are JavaScript functions, but they impose two additional rules:
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. There is just one other valid place to call Hooks — your own custom Hooks.

***
<br />







# useState
It lets you add some local state to function components.

React will preserve this state between re-renders.

It returns a pair: the current state value and a function that lets you update it. It’s similar to **this.setState** in a class, except it doesn’t merge the old and new state together.

The only argument to **useState** is the initial state.

```javascript
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>Click me</button>
      <button onClick={() => setCount(prevCount => (prevCount + 2))}>Click me to add count+2</button>
    </div>
  );
}
```

***
<br />







# useEffect
The Effect hook lets you perform the side effects in functional components.

It is a close replacement for **componentDidMount**, **componentDidUpdate**, and **componentWillUnmount**, but unified into a single API.

The first argument is a callback that will be fired after browser layout and paint.

The second argument is an array of values (usually props):
* When it is not present, the callback will always be fired after every render.
* When it is an empty list, the callback will only be fired once, similar to **componentDidMount**.
* If any of the value in the array changes, the callback will be fired after every render, similar to **componentDidUpdate**.

But if you want to manipulate DOM in the effect, and want to make sure it happens before browser paint, you need to use **useLayoutEffect**. The syntax is the same as **useEffect**.

```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';

function Example() {
  /**
   * Add mousemove event on componentDidMount and remove event on componentWillUnmount
   */
  const [x, setX] = useState(0);
  const [y, setY] = useState(0);
  useEffect(() => {
    // Treated as componentDidMount
    console.log('useEffect called');
    const logMousePosition = (e) => {
      console.log('Mousemove event');
      setX(e.clientX);
      setY(e.clientY);
    }
    window.addEventListener('mousemove', logMousePosition);

    // Treated as componentWillUnmount
    return () => {
      console.log('Component unmounting code');
      window.removeEventListener('mousemove', logMousePosition);
    }
  }, []);

  /**
   * Load posts on componentDidMount
   * And load a specific post on componentDidMount & componentDidUpdate
   */
  const [posts, setPosts] = useState([]);
  const [postId, setPostId] = useState(1);
  useEffect(() => {
    axios.get('https://jsonplaceholder.typicode.com/posts')
      .then(res => setPosts(res.data))
      .catch(console.error);
  }, []);
  useEffect(() => {
    axios.get('https://jsonplaceholder.typicode.com/posts/${postId}')
      .then(res => console.log('Post =', res.data))
      .catch(console.error);
  }, [postId]);

  return (
    <div>
      <p>Mouse position is: x:{x} & y:{y}</p>
      <div>
        <ul>
          {posts.map(post => <li key={post.id} onClick={() => setPostId(post.id)}>{post.title}</li>)}
        </ul>
      </div>
    </div>
  );
}
```

***
<br />







# useContext
Context is like state, but instead of being confined to a component, it is global to your application. It is application-level state.

Context (mostly) replaces **Redux**. Well, typically. It fills the same need as Redux.

It is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language.

It provides a way to pass data through the component tree without having to pass props down manually at every level, no **prop-drilling**.

> Prop-drilling is the condition where you find yourself having to pass down props through components that do not use those props just to get them to the appropriate child components.

Context allows you to create a wormhole where stuff goes in and a wormhole in a child component where that same data comes out and the stuff in the middle doesn't know it's there.

**useContext** allows a functional component to use the context system and just pulls the data out when given a Context object as a parameter. It requires 3 following things:

<br />



### Create a context
We access this API using **React.createContext()**.

Calling this factory function returns an object with two React components in it: a **Provider** and a **Consumer**.

```javascript
import { createContext } from "react";

// Create a context for the theme with the default value
const ThemeContext = createContext(["green", () => {}]);
export default ThemeContext;
```

<br />



### Provider
Provide a context value at high-level in component tree.

You have to wrap your app in a **Provider**. This is the mechanism by which React will notify the higher components to re-render whenever our context changes.

**Side note**: if your context is read only (meaning it will never change) you actually can skip wrapping your app in a Provider.

```javascript
import React, { useState } from "react";
import ThemeContext from 'ThemeContext';

const App = (props) => {
  const theme = useState("darkblue");
  return (
    <ThemeContext.Provider value={theme}>
      <ComponentE />
    </ThemeContext.Provider>
  );
}

export default App;
```

<br />



### Consumer
A Consumer is how you consume from the provider. A Consumer accepts a function as a child and gives it the context which you can use. We will not be using the Consumer directly: a function called **useContext** will do that for us.

All Consumers are re-rendered whenever the Provider value changes. Changes are determined by comparing the new and old values using the same algorithm as **Object.is**.

**useContext** is how you get the context data out of a given context.

```javascript
import { ThemeContext } from './ThemeContext';

const ComponentE = (props) => {
  const [theme] = useContext(ThemeContext);
  return (
    <button style={{ backgroundColor: theme }} onClick={this.toggleModal}>
      Adopt {name}
    </button>
  );
}
```

```javascript
import ThemeContext from "./ThemeContext";

// replace button
<ThemeContext.Consumer>
  {([theme]) => (
    <button style={{ backgroundColor: theme }} onClick={this.toggleModal}>
      Adopt {name}
    </button>
  )}
</ThemeContext.Consumer>;
```

***
<br />







# useReducer
**useReducer** is a hook that is used for state management.

It is an alternative to **useState**.

**useState** is built using **useReducer**.

If you have any business logic for data transmission/manipulation, then go with **useReducer** intead of **useState**.

```javascript
import React, { useReducer } from 'react';

const initialState = {
  counter: 0
};
const reducer = (state, action) => {
  switch(action.type) {
    case 'increment':
      return {counter: state.counter + 1};
    case 'decrement':
      return {counter: state.counter - 1};
    case 'reset':
      return initialState;
    default:
      return state;
  }
}

const Counter = () => {
  const [count, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <button onClick={() => dispatch({type: 'increment'})}>Increment</button>
      <button onClick={() => dispatch({type: 'decrement'})}>Decrement</button>
      <button onClick={() => dispatch({type: 'reset'})}>Reset</button>
      <p>Count: {count.counter}</p>
    </div>
  );
}

export default Counter;
```

***
<br />







# useCallback
This hook is useful when you have a component with a child frequently re-rendering, and you pass a callback to it.

Pass an inline callback and an array of dependencies. **useCallback** will return a memoized version of the callback that only changes if one of the dependencies has changed. This is useful when passing callbacks to optimized child components that rely on reference equality to prevent unnecessary renders.

The array of dependencies is not passed as arguments to the callback. Every value referenced inside the callback should also appear in the dependencies array.

The solution here is that any time the counter is updated, all the 3 functions are not re-created again.

```javascript
import React, { useState, useCallback } from 'react';

const Counter = () => {
  const [count, setCount] = useState(0);
  const [otherCounter, setOtherCounter] = useState(0);

  const increment = useCallback(() => {
    setCount(count + 1)
  }, [count]);
  const decrement = useCallback(() => {
    setCount(count - 1)
  }, [count]);
  const incrementOtherCounter = useCallback(() => {
    setOtherCounter(otherCounter + 1)
  }, [otherCounter]);

  return (
    <>
      Count: {count}
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={incrementOtherCounter}>incrementOtherCounter</button>
    </>
  )
}
```

***
<br />







# useMemo
**useMemo** allows you to apply memoization to any value type (not just functions).

It does this by accepting a function which returns the value and then that function is only called when the value needs to be retrieved (which typically will only happen once each time an element in the dependencies array changes between renders).

```javascript
function RenderPrimes({iterations, multiplier}) {
  const primes = React.useMemo(
    () => calculatePrimes(iterations, multiplier),
    [iterations, multiplier]
  )
  return <div>Primes! {primes}</div>
}
```

***
<br />







# Custom Hooks
A custom Hook is a javascript function whose name starts with **”use”** and that may call other Hooks.

Building your own Hooks lets you extract component logic into reusable functions.

```javascript
import { useState, useEffect } from 'react';

function useFriendStatus(friendID) {
  const [isOnline, setIsOnline] = useState(null);

  useEffect(() => {
    function handleStatusChange(status) {
      setIsOnline(status.isOnline);
    }

    ChatAPI.subscribeToFriendStatus(friendID, handleStatusChange);
    return () => {
      ChatAPI.unsubscribeFromFriendStatus(friendID, handleStatusChange);
    };
  });

  return isOnline;
}
```

***
<br />


