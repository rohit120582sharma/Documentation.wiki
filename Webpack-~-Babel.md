If using features of ES6, _**Webpack**_ needs _**Babel**_ to process ES6 into ES5 syntaxes in order to work.

Let’s install Babel into our project:

```console
npm install --save-dev @babel/core @babel/preset-env @babel/preset-react babel-preset-stage-2 babel-loader
```

Why do we need these packages?
* _**@babel/core**_ is the main dependency that includes babel transform script.
* _**@babel/preset-env**_ is the default Babel preset used to transform ES6+ into valid ES5 code. Optionally configures browser polyfills automatically.
* _**@babel/preset-react**_ is used for transforming JSX and React class syntax into valid JavaScript code. It includes the following plugins/presets:
    * preset-flow
    * syntax-jsx
    * transform-react-jsx
    * transform-react-display-name
* _**babel-preset-stage-2**_ includes the following plugins which allow parsing _**state**_ property and any other class level properties:
    * syntax-dynamic-import
    * transform-class-properties
* _**babel-loader**_ is a webpack loader that hooks Babel into webpack. We will run Babel from webpack with this package.

<br />



### Plugins
In order to start compiling various features you need to install plugins:
```console
npm install --save-dev babel-plugin-syntax-dynamic-import babel-plugin-transform-class-properties babel-plugin-transform-object-rest-spread
```

* _**babel-plugin-syntax-dynamic-import**_ plugin allows parsing of _**import()**_
* _**babel-plugin-transform-class-properties**_ - In JavaScript, current class syntax only allows for you to define methods inside of a class, nothing else. This plugin will transform class properties in such a way that you can define class properties using property initializer syntax (ie. by using the **=** assignment operator).
* _**babel-plugin-transform-object-rest-spread**_ plugin allows Babel to transform rest properties for object destructuring assignment and spread properties for object literals.

<br />



### Configuration file
In order to use Babel presets, create a new _**.babelrc**_ file:
```json
{
    "presets": [
        "@babel/preset-env",
        "@babel/preset-react"
    ],
    "plugins": [
        "transform-object-rest-spread",
        "transform-class-properties",
        "syntax-dynamic-import",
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



