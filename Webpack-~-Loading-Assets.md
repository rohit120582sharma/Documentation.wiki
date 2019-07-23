## Adding SCSS
In order to add the SCSS processor into our React application, we will require both sass and loader packages for webpack:

```console
npm install --save-dev style-loader css-loader sass-loader node-sass
```

* _**sass-loader**_ loads a `.scss` file and compiles it to `css`. The _**sass-loader**_ is dependent on another loader _**node-sass**_ which allows you to natively compile `.scss` files to `css` at incredible speed and automatically via a connect middleware.
* _**css-loader**_ interprets syntax like `@import` and `url()` and resolves them.
* _**style-loader**_ adds CSS to the DOM by injecting a `<style>` tag. It's recommended to combine style-loader with the _**css-loader**_.

<br />

Import our _**app.scss**_ file from _**app.js**_:

```javascript
import "./style/app.scss";
```

<br />

We have to update webpack configuration _**module**_ property slightly:

```javascript
module: {
	rules: [
		{
			test: /\.css$/,
			use: ['style-loader', 'css-loader']
		},
		{
			test: /\.(scss|sass)$/,
			use: ['style-loader', 'css-loader', 'sass-loader']
		}
	]
}
```
***
<br />




## Adding images
It resolves _**import/require()**_ on a file into a url and emits the file into the output directory. Usually used for images etc.

```console
npm install --save-dev file-loader
```

<br />

Import image file from _**app.js**_:

```javascript
import img from './file.png';
```

<br />

We have to update webpack configuration _**module**_ property slightly:

```javascript
module: {
	rules: [
		{
			test: /\.(png|jpe?g|gif|svg)$/,
			use: ['file-loader']
		}
	]
}
```
***
<br />