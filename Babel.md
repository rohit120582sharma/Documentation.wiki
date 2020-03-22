If using features of ES6, **Webpack**/**Parcel** needs **Babel** to process ES6 into ES5 syntaxes in order to work.

***
<br />







## Installation
First, we should install the package. For this, open your terminal, navigate to the root directory of your project and run the following:
```bash
# For core
$ npm install --save-dev @babel/core

# For presets
$ npm install --save-dev @babel/preset-env @babel/preset-react

# For plugins
$ npm install --save-dev @babel/plugin-proposal-class-properties
$ npm install --save-dev @babel/plugin-syntax-dynamic-import
$ npm install --save-dev @babel/plugin-proposal-object-rest-spread
$ npm install --save-dev babel-plugin-module-resolver

# For webpack
$ npm install --save-dev babel-loader
```


#### Core
* _**@babel/core**_ is the main dependency that includes babel transform script.


#### Presets
* _**@babel/preset-env**_ is the default Babel preset used to transform ES6+ into valid ES5 code. Optionally configures browser polyfills automatically.
* _**@babel/preset-react**_ is used for transforming JSX and React class syntax into valid JavaScript code. It includes the following plugins/presets:
    * preset-flow
    * syntax-jsx
    * transform-react-jsx
    * transform-react-display-name


#### Plugins
In order to start compiling various features you need to install plugins:
* _**@babel/plugin-syntax-dynamic-import**_ plugin allows parsing of _**import()**_
* _**@babel/plugin-proposal-class-properties**_ - In JavaScript, current class syntax only allows for you to define methods inside of a class, nothing else. This plugin will transform class properties in such a way that you can define class properties using property initializer syntax (ie. by using the **=** assignment operator).
* _**@babel/plugin-proposal-object-rest-spread**_ plugin allows Babel to transform rest properties for object destructuring assignment and spread properties for object literals.
* _**babel-plugin-module-resolver**_ plugin to add a new resolver for your modules when compiling your code using Babel. This plugin allows you to add new "root" directories that contain your modules. It also allows you to setup a custom alias for directories, specific files, or even other npm modules.


#### Webpack
* _**babel-loader**_ is a webpack loader that hooks Babel into webpack. We will run Babel from webpack with this package.

***
<br />







## Configuration file
In order to use Babel presets, create a new **.babelrc** file:
```json
{
    "presets": [
        "@babel/preset-env",
        "@babel/preset-react"
    ],
    "plugins": [
        "@babel/plugin-proposal-object-rest-spread",
        "@babel/plugin-proposal-class-properties",
        "@babel/plugin-syntax-dynamic-import",
        [
            "module-resolver",
            {
                "cwd": "babelrc",
                "root": ["./src"],
                "extensions": [
                    ".js"
                ],
                "alias": {
                    "common": "./src/common",
                    "assets": "./src/assets",
                    "modules": "./src/modules",
                    "nav": "./src/nav",
                    "test": "./src/test",
                    "translations": "./src/translations",
                    "api.config": "./src/api.config"
                }
            }
        ]
    ]
}
```



