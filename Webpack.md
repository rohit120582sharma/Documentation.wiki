Webpack is a module bundling system which means a bundler compiles JavaScript written using some kind of module system like AMD, CommonJS, ES-6 Module etc into plain JavaScript to run in browser. It takes modules with dependencies and generates static assets representing those modules.

Webpack roams over your application source code, looking for `import` statements, building a dependency graph, and emitting one or more bundles. With plugins and rules, Webpack can preprocess and minify different non-JavaScript files such as TypeScript, SASS, and LESS files.

Webpack can bundle any kind of file: JavaScript, TypeScript, CSS, SASS, LESS, images, HTML, fonts, whatever. Webpack itself only understands JavaScript files. Teach it to transform non-JavaScript file into their JavaScript equivalents with loaders. When a pattern matches the filename, Webpack processes the file with the associated loader.

### Features
* It is NodeJS-based tool and works with Node/NPM that reads configuration from a JavaScript commonjs module file
* Open source and Platform independent
* Mainly used to transpile (compile) JS modules
* Various "loaders" and "plug-ins" need to be involved for specific transpilations
* Configured through "webpack.config.js"
***
<br />







# Packages
### Webpack
The Command Line Interface (CLI) to configure and interact with your build. It is simply used to kick off the process using a configuration file and a few flags (e.g. `--env`).

```console
yarn add webpack -D
```


### Babel (Transpiling)
Babel doesn’t transpile any code without explicitly telling it what to do. It just moves the files from one place to another. The `.babelrc` file is the configuration file for Babel to give instructions on what to do by installing plugins and presets.

* **babel-core** - Babel compiler core. The node API for babel has been moved to `babel-core`.

* **babel-loader** - It allows transpiling JavaScript files using Babel and webpack.

* **babel-polyfill** - Since Babel only transforms syntax (like arrow functions), you can use `babel-polyfill` in order to support new globals such as Promise or new native methods like String.padStart (left-pad).

In order to start compiling various features you need to install plugins.

* **babel-plugin-syntax-dynamic-import** - This plugin allows parsing of `import()`.

* **babel-plugin-transform-class-properties** - In JavaScript, current class syntax only allows for you to define methods inside of a class, nothing else. This plugin will transform class properties in such a way that you can define class properties using property initializer syntax (ie. by using the `=` assignment operator).

* **babel-plugin-transform-object-rest-spread** - This plugin allows Babel to transform rest properties for object destructuring assignment and spread properties for object literals.

These dependencies aren’t easy to keep track and if you don’t want to manually specify them all you may install a preset instead.

* **babel-preset-env** - It compiles `ES2015+` down to `ES5` by automatically determining the Babel plugins and polyfills you need based on your targeted browser or runtime environments. You can also configure it to only include the polyfills and transforms needed for the browsers you support.

* **babel-preset-react** - It allows Babel to parse the `JSX` syntax and turns them into React function calls. It includes the following plugins/presets:
    * preset-flow
    * syntax-jsx
    * transform-react-jsx
    * transform-react-display-name

* **babel-preset-stage-2** - It includes the following plugins which allow parsing `state` property and any other class level properties:
    * syntax-dynamic-import
    * transform-class-properties

```console
yarn add babel-core babel-loader babel-polyfill -D

yarn add babel-preset-env babel-preset-react babel-preset-stage-2 -D

yarn add babel-plugin-syntax-dynamic-import babel-plugin-transform-class-properties babel-plugin-transform-object-rest-spread -D
```


### Loading assets (CSS, SCSS, Images)
* **css-loader** - It interprets `@import` and `url()` like `import/require()` and will resolve them.

* **style-loader** - It adds CSS to the DOM by injecting a `<style>` tag. It's recommended to combine style-loader with the `css-loader`.

* **sass-loader** - It loads a Sass/SCSS file and compiles it to CSS. The `sass-loader` is dependent on another loader `node-sass` which allows you to natively compile `.scss` files to `css` at incredible speed and automatically via a connect middleware.

* **file-loader** - It instructs Webpack to emit the required object as file and to return its public URL. Usually used for images etc.

```console
yarn add css-loader style-loader sass-loader node-sass file-loader raw-loader image-webpack-loader -D
```


### Create landing html
The `html-webpack-plugin` simplifies creation of HTML files to serve your bundles.

```console
yarn add html-webpack-plugin -D
```


### Performance increase
The `SplitChunksPlugin` is an opt-in feature that creates a separate file (known as a `chunk`), consisting of common modules shared between multiple entry points.

**Cache busting** - we use `[hash:x]` to create a hash with x, the number of characters you need.

**Cleanup**

```console
yarn add rimraf -D
```


### Webpack Dev Server
Use webpack with a development server that provides live reloading. This should be used for development only.

```console
yarn add webpack-dev-server -D
```


### Webpack Based Deployments
The `DefinePlugin` allows you to create global constants which can be configured at compile time. This can be useful for allowing different behavior between development builds and release builds.
***
<br />







# Configuration
You determine what webpack does and how it does with a JavaScript configuration file, **`webpack.config.js`**. The configuration imports dependencies with `require` statements and exports several objects as properties of a `module.exports` object.
* **devtool** — this option controls if and how source maps are generated.
* **entry** — the entry-point files that define the bundles. Webpack inspects that file and traverses its `import` dependencies recursively.
* **output** — the output folder path and output bundled file-name.
* **resolve** — configure how modules are resolved. `resolve.extensions` automatically resolve certain extensions.
* **module.rules** — module is an object with rules for deciding how files are loaded.
* **plugins** — creates instances of the plugins.
***
<br />







# Features
## Hot Module Replacement
HMR allows all kinds of modules to be updated at runtime without the need for a full refresh. HMR is not intended for use in production, meaning it should only be used in development.

```JavaScript
// webpack.config.js
module.exports = {
	devServer: {
		hot: true
	},
	plugins: [
		new webpack.HotModuleReplacementPlugin()
	]
}
```



## Tree Shaking
The new webpack 4 release expands on this capability with a way to provide hints to the compiler via the "`sideEffects`" `package.json` flag to denote which files in your project are "pure" and therefore safe to prune if unused. So we can simply mark the property as false to inform webpack that it can safely prune unused exports.
```JavaScript
// package.json
{
	"sideEffects": false
}
```



## Code Splitting
Code splitting allows you to split your code into various bundles which can then be loaded on demand or in parallel.

There are three general approaches to code splitting available:

### Entry Points
Manually split code using entry configuration.

`Cache busting` - we use [hash:x] to create a hash with x, the number of characters you need.

As mentioned there are some pitfalls to this approach:
* If there are any duplicated modules between entry chunks they will be included in both bundles.
* It isn't as flexible and can't be used to dynamically split code with the core application logic.

```JavaScript
entry: {
	index: './src/index.js',
	another: './src/another-module.js'
},
output: {
	filename: '[name].[hash:8].bundle.js',
	path: path.resolve(__dirname, 'dist'),
	publicPath: '/'
}
```

### Prevent Duplication
The `SplitChunksPlugin` allows us to extract common dependencies into an existing entry chunk or an entirely new chunk.

```JavaScript
plugins: [
	new webpack.optimize.SplitChunksPlugin({
		name: true
	})
]
```

### Lazy Loading (Dynamic Imports)
Two similar techniques are supported by webpack when it comes to dynamic code splitting. The first and more preferable approach is to use the `import()` syntax for dynamic imports. Note the use of `chunkFilename`, which determines the name of non-entry chunk files.

```JavaScript
output: {
	filename: '[name].[hash:8].bundle.js',
	chunkFilename: '[name].bundle.js',
	path: path.resolve(__dirname, 'dist'),
	publicPath: '/'
}
```
***
<br />







# React
### Hot Module Replacement
There are two steps to achieve it based on other packages used in the project:
1. `devServer.hot` and `hotModuleReplacementPlugin` enable webpack's Hot Module Replacement feature.
1. [https://github.com/rohit120582sharma/Documentation/wiki/React~Building-Tools#hot-module-replacement](https://github.com/rohit120582sharma/Documentation/wiki/React~Building-Tools#hot-module-replacement)

### React Router and Code Splitting (Route-based splitting vs. Component-based splitting)
Lazy loading is a great way to optimize your site, and it does that by splitting your code at logical breakpoints around components, and then loading it once the user has done something that requires, or will require, a new block of code.

We have 2 options for loading components with dynamic imports:

* **react-loadable** - It is a small library that makes component-centric code splitting incredibly easy in React. `Loadable` is a higher-order component (a function that creates a component) which lets you dynamically load any module before rendering it into your app.

* Custom higher order component [https://github.com/rohit120582sharma/Documentation/wiki/React~Routing#lazy-loading](https://github.com/rohit120582sharma/Documentation/wiki/React~Routing#lazy-loading)

Also we would require Babel with following presets for transpiling the code:
* babel-plugin-syntax-dynamic-import
* babel-preset-stage-2

```console
yarn add react-loadable
yarn add babel-preset-stage-2 babel-plugin-syntax-dynamic-import -D
```
***
<br />







# Final
```JavaScript
// package.json
"scripts": {
	"start:dev": "webpack-dev-server",
	"clean": "rimraf dist",
	"build": "NODE_ENV=production && yarn clean && webpack --config webpack.prod.config.js -p"
}
```

```JavaScript
// .babelrc
{
	"presets": ["env", "stage-2", "react"],
	"plugins": ["transform-object-rest-spread", "transform-class-properties", "syntax-dynamic-import"]
}
```

```JavaScript
// webpack.config.js
const webpack = require('webpack');
const path = require('path');
const htmlWebpackPlugin = require('html-webpack-plugin');

const BUILD_PATH = path.join(__dirname, 'dist');
const APP_PATH = path.join(__dirname, 'src');

const VENDOR_LIBS = ['react', 'react-dom', 'react-router-dom', 'axios', 'redux', 'redux-saga', 'react-redux'];

var config = {
	devtool: 'cheap-module-eval-source-map',
	entry: {
		bundle: APP_PATH + '/index.js',
		vendor: VENDOR_LIBS
	},
	output: {
		path: path.resolve(__dirname, 'dist'),
		filename: '[name].[hash:8].js',
		publicPath: '/'
	},
	resolve: {
		extensions: ['.json', '.js', '.jsx']
	},
	module: {
		rules: [
			{
				test: /\.html$/,
				exclude: /node_modules/,
				use: {
					loader: 'raw-loader'
				}
			},
			{
				test: /\.(js|jsx)$/,
				exclude: '/node_modules/',
				loader: 'babel-loader',
				options: {
					babelrc: false,
					presets: ["env", "stage-2", "react"],
					plugins: ["transform-object-rest-spread", "transform-class-properties", "syntax-dynamic-import"]
				}
			},
			{
				test: /\.ts$/,
				exclude: [
					"node_modules",
					"./src/**/*.spec.ts"
				],
				use: 'ts-loader'
			},
			{
				test: /\.css$/,
				use: ['style-loader', 'css-loader']
			},
			{
				test: /\.scss$/,
				use: ['style-loader', 'css-loader', 'sass-loader']
			},
			{
				test: /\.(jpe?g|png|gif|svg)$/i,
				use: 'file-loader'
			}
		]
	},
	devServer: {
		contentBase: BUILD_PATH,
		port: 9000,
		compress: true,
		disableHostCheck: false,
		open: true,
		hot: true
	},
	plugins: [
		new htmlWebpackPlugin({
			template: 'src/index.html'
		}),
		/*new webpack.optimize.CommonsChunkPlugin({
			names: ['vendor', 'manifest']
		}),*/
		new webpack.optimize.SplitChunksPlugin({
			names: true
		}),
		new webpack.HotModuleReplacementPlugin(),
		new webpack.DefinePlugin({
			'process.env.NODE_ENV': JSON.stringify(process.env.NODE_ENV)
		}),
		new webpack.ProvidePlugin({
			$: "jquery",
			jQuery: "jquery",
			"window.jQuery": "jquery"
		}),
		new webpack.ContextReplacementPlugin(
			/angular(\\|\/)core/,
			path.resolve(__dirname, '../src')
		)
	],
	cache: true
};

module.exports = config;
```

```JavaScript
// webpack.prod.config.js
var config = {
	devtool: 'cheap-module-source-map',
	output: {
		filename: '[name].[chunkhash:8].js',
	},
	plugins: [
		new htmlWebpackPlugin({
			title: 'My Demo App',
			filename: 'index.html',
			template: 'src/index.html',
		}),
		new webpack.optimize.UglifyJsPlugin()
	]
};

module.exports = config;
```