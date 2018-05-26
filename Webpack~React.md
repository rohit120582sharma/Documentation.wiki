# Hot Module Replacement
Hot Module Replacement (HMR) exchanges, adds, or removes modules while an application is running, without a full reload. This can significantly speed up development in a few ways:

* Retain application state which is lost during a full reload.
* Save valuable development time by only updating what's changed.
* Tweak styling faster -- almost comparable to changing styles in the browser's debugger.


### Setup
Go to project root directory and run
```Console
npm run eject
```

Install React Hot Loader
```Console
npm install --save-dev react-hot-loader
```

In `config/webpack.config.dev.js`, first configure `devServer.hot` and `hotModuleReplacementPlugin` to enable webpack's Hot Module Replacement feature:
```JavaScript
module.exports = {
	devServer: {
		hot: true
	},
	plugins: [
		new webpack.HotModuleReplacementPlugin()
	]
}
```

Then add `'react-hot-loader/babel'` to Babel loader configuration. The loader should now look like:
```JavaScript
{
	test: /\.(js|jsx)$/,
	include: paths.appSrc,
	loader: require.resolve('babel-loader'),
	options: {
		// This is a feature of `babel-loader` for Webpack (not Babel itself).
		// It enables caching results in ./node_modules/.cache/babel-loader/
		// directory for faster rebuilds.
		cacheDirectory: true,
		plugins: ['react-hot-loader/babel'],
	},
}
```

Mark your App (`src/index.js`) as hot-exported:
```JavaScript
// ./containers/App.js
import React from 'react'
import { hot } from 'react-hot-loader'

const App = () => <div>Hello World!</div>

export default hot(module)(App)
```
***
<br />






# Component-based Code Splitting
Lazy loading is a great way to optimize your site, and it does that by splitting your code at logical breakpoints around components, and then loading it once the user has done something that requires, or will require, a new block of code.

We have 2 options for loading components with dynamic imports:

* **react-loadable** - It is a small library that makes component-centric code splitting incredibly easy in React. `Loadable` is a higher-order component (a function that creates a component) which lets you dynamically load any module before rendering it into your app.

* [Custom higher order component](https://github.com/rohit120582sharma/Documentation/wiki/React~Performance-&-Optimization#code-splitting--lazy-loading)

Also we would require [Babel](https://github.com/rohit120582sharma/Documentation/wiki/Webpack#babel-transpiling) configuring [`.babelrc`](https://github.com/rohit120582sharma/Documentation/wiki/Webpack#final) with following presets and plugins for transpiling the code:
* [babel-plugin-syntax-dynamic-import](https://github.com/rohit120582sharma/Documentation/wiki/Webpack#babel-transpiling)
* [babel-preset-stage-2](https://github.com/rohit120582sharma/Documentation/wiki/Webpack#babel-transpiling)
