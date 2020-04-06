Instead of downloading the entire app before users can use it, code splitting allows you to split your code into small chunks which you can then load on demand.

It is also referred as **lazy loading**. So lazy loading is a great way to optimize your site, and it does that by splitting your code at logical breakpoints, and then loading it once the user has done something that requires, or will require, a new block of code. This speeds up the initial load of the application and lightens its overall weight as some blocks may never even be loaded.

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

We have 2 options for loading components with dynamic imports:
* **[loadable-components](https://github.com/gregberge/loadable-components)** - It  is a library for loading components with dynamic imports. It handles all sorts of edge cases automatically and makes code splitting simple!
* Custom higher order component

<br />

**Where should I use it?**
* Route level splitting
* Component level splitting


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