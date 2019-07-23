Linter is a program that checks our code for any error or warning that can cause bugs.

JavaScript’s linter, _**ESLint**_, is a very flexible linting program that can be configured in many ways.

Let’s install ESLint into our project:

```console
npm install --save-dev eslint eslint-loader babel-eslint eslint-config-react eslint-plugin-react
```

* _**eslint**_ is the core dependency for all functionalities
* _**eslint-loader**_ enables us to hook eslint into webpack
* _**babel-eslint**_ is a parser that enables eslint to lint all valid ES6+ codes
* _**eslint-config-react**_ and _**eslint-plugin-react**_ are both used to enable ESLint to use pre-made rules

<br />

Since we already have webpack, we only have to modify the config slightly:
```javascript
module.exports = {
	// modify the module
	module: {
		rules: [
			{
				test: /\.(js|jsx)$/,
				exclude: /node_modules/,
				use: ['babel-loader', 'eslint-loader'] // include eslint-loader
			}
		]
	},
};
```

<br />

Then create an eslint config file named _**.eslintrc**_ with this content:
```json
{
	"parser": "babel-eslint",
	"extends": "react",
	"env": {
		"browser": true,
		"node": true
	},
	"settings": {
		"react": {
			"version": "detect"
		}
	}
}
```

This configuration tells ESLint to:
* Parse the code using _**babel-eslint**_ before you're checking it.
* Check if all the rules from our React rules config is passed.
* Take global variables from the environment of browser and node.
* If it’s React code, take the version from the module itself. That way the user won’t have to specify the version manually.
* Rather than specifying our own rules manually, we simply extend react rules which were made available by _**eslint-config-react**_ and _**eslint-plugin-react**_.

<br />

Unfortunately the only way to really figure out how to fix ESLint errors is by looking at the documentation for rules. There’s a quick way to fix ESLint errors by using _**eslint--fix**_, and it’s actually good for a quick fix.

Let’s add a script on our _**package.json**_ file:

```javascript
"scripts": {
	"eslint-fix": "eslint --fix \“src/**/*.js\“", // the eslint script
},
```



