Code splitting is one of the most compelling features of webpack. This feature allows you to split your code into various bundles which can then be loaded on demand or in parallel. It can be used to achieve smaller bundles and control resource load prioritization which, if used correctly, can have a major impact on load time.

There are two general approaches to code splitting available:
* **Entry Points:**
    * Manually split code using _**entry**_ configuration
    * Use the _**SplitChunksPlugin**_ to dedupe and split chunks
* **Dynamic Imports:**
    * Split code via inline function calls within modules

<br />






## Entry Points
This is by far the easiest and most intuitive way to split code. However, it is more manual and as mentioned there are some pitfalls to this approach:
* If there are any duplicated modules between entry chunks they will be included in both bundles.
* It isn't as flexible and can't be used to dynamically split code with the core application logic.

The _**SplitChunksPlugin**_ allows us to extract common dependencies into an existing entry chunk or an entirely new chunk. It can be configured via **`optimization.splitChunks`**.

The SplitChunksPlugin also has some great properties:
* It never downloads unneeded module (as long you don’t enforce chunk merging via `name`)
* It’s on by default for async chunks
* It handles vendor splitting with multiple vendor chunks

As we know, the _**SplitChunksPlugin**_ can be used to split modules out into separate bundles. Webpack provides an optimization feature to split runtime code into a separate chunk using the **`optimization.runtimeChunk`** option. Set it to **`single`** to create a single runtime bundle for all chunks.

It's also good practice to extract third-party libraries, such as _lodash_ or _react_, to a separate vendor chunk as they are less likely to change than our local source code. This step will allow clients to request even less from the server to stay up to date. This can be done by using the **`cacheGroups`** option.

Also good to have **`optimization.moduleIds`** with **`hashed`** option to maintain the same hash and not updating the chunks filename if there is no change in their content.

```javascript
const path = require('path');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
	entry: {
		index: './src/index.js',
		another: './src/another-module.js'
	},
	output: {
		filename: '[name].[contenthash].bundle.js',
		path: path.resolve(__dirname, 'dist')
	},
	optimization: {
		moduleIds: 'hashed',
		runtimeChunk: 'single',
		splitChunks: {
			cacheGroups: {
				vendor: {
					test: /[\\/]node_modules[\\/]/,
					name: 'vendors',
					chunks: 'all'
				}
			}
		}
	},
	plugins: [
		new CleanWebpackPlugin(),
		new HtmlWebpackPlugin({
			title: 'Caching'
		})
	]
}
```


