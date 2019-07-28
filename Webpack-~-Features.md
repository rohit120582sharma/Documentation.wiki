## Hot Module Replacement
HMR allows all kinds of modules to be updated at runtime without the need for a full refresh. **HMR** is not intended for use in **production**, meaning it should only be used in **development**.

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
<br />




## Tree Shaking
The new webpack 4 release expands on this capability with a way to provide hints to the compiler via the **"sideEffects"** in **package.json** flag to denote which files in your project are "pure" and therefore safe to prune if unused. So we can simply mark the property as false to inform webpack that it can safely prune unused exports.
```JavaScript
// package.json
{
	"sideEffects": false
}
```
<br />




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