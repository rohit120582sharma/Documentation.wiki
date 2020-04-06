Instead of downloading the entire app before users can use it, code splitting allows you to split your code into small chunks which you can then load on demand.

It is also referred as **lazy loading**. So lazy loading is a great way to optimize your site, and it does that by splitting your code at logical breakpoints, and then loading it once the user has done something that requires, or will require, a new block of code. This speeds up the initial load of the application and lightens its overall weight as some blocks may never even be loaded.

**Where should I use it?**
* Route level splitting
* Component level splitting

***
<br />







## Setup
First we would require to configure [Webpack](https://github.com/rohit120582sharma/Documentation/wiki/Webpack-~-Code-Splitting#dynamic-imports--lazy-loading) & [Babel](https://github.com/rohit120582sharma/Documentation/wiki/Babel) and then provide with following presets and plugins for transpiling the code to support dynamic **import()**:
* [@babel/preset-react](https://babeljs.io/docs/en/babel-preset-react)
* [@babel/plugin-syntax-dynamic-import](https://babeljs.io/docs/en/babel-plugin-syntax-dynamic-import/)
    * This is a syntax-only plugin, meaning Babel won’t do any additional transformations. The plugin simply allows Babel to parse dynamic imports so webpack can bundle them as a code split.

Your **.babelrc** should look something like this:
```json
{
  "presets": ["@babel/preset-react"],
  "plugins": ["@babel/plugin-syntax-dynamic-import"]
}
```

Now the project setup supports code splitting via dynamic **import()**. The import() function-like form takes the **module** name as an argument and returns a **Promise** which always resolves to the namespace object of the module.

<br />


**We have 3 options for loading components with dynamic imports:**
* **[loadable-components](https://github.com/gregberge/loadable-components)** - It  is a library for loading components with dynamic imports. It handles all sorts of edge cases automatically and makes code splitting simple!
* React.lazy() & Suspense
* Custom higher order component

***
<br />







## React.lazy() & Suspense
We formerly used **@loadable/components** to achieve this but now we have **React.lazy()** in react core. If you need SSR (Server Side Rendering) or Library splitting, then **@loadable/component** is the solution.

#### React.lazy()
* It is a new function in react that lets you load react components lazily through code splitting without help from any additional libraries.
* The **React.lazy** function provides a built-in way to separate components in an application into separate chunks of JavaScript with very little legwork. You can then take care of loading states when you couple it with the **Suspense** component.

#### Suspense
* Suspense is a component required by the lazy function basically used to wrap lazy components. Multiple lazy components can be wrapped with the suspense component. It takes a fallback property that accepts the react elements you want to render as the lazy component is being loaded.
* Suspense is like an error catcher, which allows us to define fallback JSX if part of the content it is wrapping has not loaded. If you think of a try catch block, the catch block is our Suspense fallback, and everything within **\<Suspense>\</Suspense>** is our try block.

```javascript
import React, { lazy, Suspense } from 'react';

const AvatarComponent = lazy(() => import('./AvatarComponent'));
const InfoComponent = lazy(() => import('./InfoComponent'));
const MoreInfoComponent = lazy(() => import('./MoreInfoComponent'));

const renderLoader = () => <p>Loading</p>;

const DetailsComponent = () => (
	<Suspense fallback={renderLoader()}>
		<AvatarComponent />
		<InfoComponent />
		<MoreInfoComponent />
	</Suspense>
)
```

***
<br />







## Custom HOC
```javascript
// asyncComponent.js
import React, { Component } from 'react';

const asyncComponent = (importComponent) => {
  return class extends Component {
    state = {
      component: null
    }
    componentDidMount(){
      importComponent()
        .then(cmp => {
          this.setState({component: cmp.default});
        })
        .catch(e => console.error);
    }
    render(){
      const Component = this.state.component;
      return (Component) ? <Component {...this.props} /> : null;
    }
  }
}

export default asyncComponent;
```

```javascript
// App.js
import React, { Component } from 'react';
import asyncComponent from './asyncComponent';
import Loader from './Loader';

const AsyncComponent = asyncComponent(() => {
  return import('./someFile.js');
});

class App extends Component {
  render(){
    return (
      <AsyncComponent loader={Loader} />
    );
  }
}
export default App;
```

***
<br />