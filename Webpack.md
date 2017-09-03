### Introduction
Webpack is a module bundling system which means a bundler compiles JavaScript written using some kind of module system like AMD, CommonJS, ES-6 Module etc into plain JavaScript to run in browser. It takes modules with dependencies and generates static assets representing those modules.

### Features
* It works with Node/NPM
* Open source and Platform independent
* Mainly used to transpile (compile) JS modules
* Various "loaders" and "plug-ins" need to be involved for specific transpilations
* Configured through "webpack.config.js"

### Steps
```sh
npm install --save-dev webpack
npm install --save-dev typescript ts-loader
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
#### webpack.config.js
```javascript
const path = require('path');
const webpack = require('webpack');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const ExtractTextPlugin = require('extract-text-webpack-plugin');


const extractSASS = new ExtractTextPlugin({
	filename: 'assets/css/style.bundle.css'
});
const extractHTML = new HtmlWebpackPlugin({
	title: 'Foodz Recipes',
	filename: 'index_dist.html',
	template: './app/index.html',
	hash: true
});


module.exports = function(env){
	return {
		entry: './app/modules/app.module.js',
                devtool: 'inline-source-map',
		devServer: {
			contentBase: './'
		},
		output: {
			path: path.resolve(__dirname, 'app'),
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
			extractHTML,
			new webpack.ProvidePlugin({
				$: "jquery",
				jQuery: "jquery",
				"window.jQuery": "jquery"
			})
		],
		watch: true
	};
}
```