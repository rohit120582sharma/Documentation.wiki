### Introduction
Webpack is a module bundling system which means a bundler compiles JavaScript written using some kind of module system like AMD, CommonJS, ES-6 Module etc into plain JavaScript to run in browser. It takes modules with dependencies and generates static assets representing those modules.

Webpack roams over your application source code, looking for `import` statements, building a dependency graph, and emitting one or more bundles. With plugins and rules, Webpack can preprocess and minify different non-JavaScript files such as TypeScript, SASS, and LESS files.

Webpack can bundle any kind of file: JavaScript, TypeScript, CSS, SASS, LESS, images, HTML, fonts, whatever. Webpack itself only understands JavaScript files. Teach it to transform non-JavaScript file into their JavaScript equivalents with loaders. When a pattern matches the filename, Webpack processes the file with the associated loader.

### Features
* It is NodeJS-based tool and works with Node/NPM that reads configuration from a JavaScript commonjs module file
* Open source and Platform independent
* Mainly used to transpile (compile) JS modules
* Various "loaders" and "plug-ins" need to be involved for specific transpilations
* Configured through "webpack.config.js"

### Steps
```Console
npm install --save-dev webpack
npm install --save-dev ts-loader
npm install --save-dev babel-core babel-loader babel-preset-es2015
npm install --save-dev url-loader raw-loader file-loader
npm install --save-dev style-loader css-loader
npm install --save-dev sass-loader node-sass
npm install --save-dev extract-text-webpack-plugin
npm install --save-dev html-webpack-plugin
npm install --save-dev rimraf
npm install --save-dev webpack-dev-server
```

### Configuration
You determine what webpack does and how it does with a JavaScript configuration file, **`webpack.config.js`**
* The configuration `imports` dependencies with require statements and exports several objects as properties of a `module.exports` object.
* entry — the entry-point files that define the bundles. Webpack inspects that file and traverses its `import` dependencies recursively.
* output — the output folder path and output bundled file-name.
* module.rules — module is an object with rules for deciding how files are loaded.
* plugins — creates instances of the plugins.
```javascript
const path = require('path');
const webpack = require('webpack');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const ExtractTextPlugin = require('extract-text-webpack-plugin');


const extractSASS = new ExtractTextPlugin({
	filename: 'assets/css/style.bundle.css'
});
const extractHTML = new HtmlWebpackPlugin({
	title: 'Todo-App',
	filename: 'index_dist.html',
	template: './src/index.html',
	hash: true
});


module.exports = function(env){
	return {
		entry: './src/app/app.bootstrap.ts',
		devtool: 'source-map',
		devServer: {
			contentBase: './'
		},
		output: {
			path: path.resolve(__dirname, 'src'),
			filename: 'assets/js/script.bundle.js'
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
					test: /\.ts$/,
					exclude: [
						"node_modules",
						"./src/**/*.spec.ts"
					],
					use: {
						loader: 'ts-loader'
					}
				},
				{
					test: /\.js$/,
					exclude: /node_modules/,
					use: {
						loader: 'babel-loader',
						options: {
							presets: ['es2015']
						}
					}
				},
				{
					test: /\.(png|woff|woff2|eot|ttf|svg)$/,
					use: {
						loader: "url-loader"
					}
				},
				{
					test: /\.(css|scss)$/,
					use: extractSASS.extract({
						fallback: 'style-loader', // use style-loader in development
						use: [
							{ loader: "css-loader" },  // translates CSS into CommonJS
							{ loader: "sass-loader" } // compiles Sass to CSS
						]
					})
				}
			]
		},
		plugins: [
			extractSASS,
			//extractHTML,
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
		cache: true,
		watch: false
	};
}
```