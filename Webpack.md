_**Webpack**_ is a module bundling system which means a bundler compiles JavaScript written using some kind of module system like _**AMD**_, _**CommonJS**_, _**ES6**_ Module etc into plain JavaScript to run in browser.

The core function of _**Webpack**_ is that it takes a bunch of JavaScript files we write in our project and turns them into a single, minified file, so that it will be quick to serve.

_**Webpack**_ roams over your application source code, looking for **`import`** statements, building a dependency graph, and emitting one or more bundles. With plugins and rules, it can preprocess and minify different non-JavaScript files such as _TypeScript_, _SASS_, and _LESS_ files.

_**Webpack**_ can bundle any kind of file: JavaScript, TypeScript, CSS, SASS, LESS, images, HTML, fonts, whatever. It itself only understands JavaScript files. Teach it to transform non-JavaScript file into their JavaScript equivalents with loaders. When a pattern matches the filename, it processes the file with the associated loader.

### Particulars
* It is _**NodeJS**_ based tool and works with _Node/NPM_ that reads configuration from a JavaScript commonjs module file
* Open source and Platform independent
* Configured through _**webpack.config.js**_
* Mainly used to transpile (compile) JS modules
* Various _**loaders**_ and _**plug-ins**_ need to be involved for specific transpilations
* **Loaders**
    * Loaders are transformations that are applied to the source code of a module. They are written as functions that accept source code as a parameter and return a new version of that code with transformations applied.
* **Plugins**
    * The plugin interface allows users to tap directly into the compilation process. Plugins can register handlers on lifecycle hooks that run at different points throughout a compilation. When each hook is executed, the plugin will have full access to the current state of the compilation.

### Features
* _**Asset Bundling**_ where webpack bundles all your assets including JavaScript, CSS, and images using loader for each file type
* _**Tree shaking**_ is a method of optimising our code bundles by eliminating any code from the final file that isn’t actually being used
* _**Code Splitting**_ to get code from server only when required which enhance the UX of your app
* _**webpack-dev-server**_ for developer productivity. Auto reload your app in the browser

### References
* [Setup React app from scratch using Webpack & Babel](https://medium.com/free-code-camp/how-to-set-up-deploy-your-react-app-from-scratch-using-webpack-and-babel-a669891033d4#bf0c)
* [Webpack-4 course](https://wanago.io/2018/07/16/webpack-4-course-part-one-entry-output-and-es6-modules/)
***
<br />







# Configure Webpack 4
First, let’s do some installation

```console
npm install --save-dev webpack webpack-dev-server webpack-cli
```

This will install:
* **webpack** — which include all core webpack functionality. The CLI to configure and interact with your build. It is simply used to kick off the process using a configuration file and a few flags _(e.g. --env)_.
* **webpack-dev-server** — it provides live reloading. This development server automatically rerun webpack when our file is changed. This should be used for development only.
* **webpack-cli** — enable running webpack from the command line

Let’s try to run _**webpack**_ by adding the following script to _**package.json**_

```json
"scripts": {
    "clean": "rimraf dist",
    "start": "webpack-dev-server --mode development",
    "build": "NODE_ENV=production && npm clean && webpack --config webpack.config.js -p"
},
```

<br />







### Configuration file
You determine what _**Webpack**_ does and how it does with a JavaScript configuration file, _**webpack.config.js**_.

The configuration imports dependencies with **`require`** statements and exports several objects as properties of a **`module.exports`** object.

* **entry** — the entry-point files that define the bundles. _**Webpack**_ inspects that file and traverses its **`import`** dependencies recursively.
* **output** — the folder path and bundled file-name for output
* **devtool** — controls if and how source maps are generated. Since webpack bundles the code, source maps are mandatory to get a reference to the original file that raised an error.
* **module.rules** — is an object with rules for deciding how files are loaded.
* **plugins** — creates instances of the plugins.

```JavaScript
const path = require('path');
const webpack = require('webpack');

const APP_DIR = path.join(__dirname, 'src');
const BUILD_DIR = path.join(__dirname, 'dist');

module.exports = {
    entry: path.join(__dirname, 'src/index.js'),
    output: {
        path: BUILD_DIR,
        filename: 'app.bundle.js'
    },
    devServer: {
        contentBase: BUILD_DIR,
    },
    devtool: 'inline-source-map',
    module: {
        rules: [
            {
                test: /\.(js|jsx)$/,
                exclude: /node_modules/,
                use: ['babel-loader']
            }
        ]
    },
    plugins: [
        new webpack.HotModuleReplacementPlugin(),
    ],
};
```

