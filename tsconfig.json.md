### Introduction
TypeScript is a primary language for Angular application development. It is a superset of JavaScript with design-time support for type safety and tooling.

Browsers can not execute TypeScript directly. Typescript must be "transpiled" into JavaScript using the tsc compiler, which requires some configuration.

### Steps
```sh
npm install typescript --save-dev
```

### Configuration
The `tsconfig.json` file specifies the root files and the compiler options required to compile the project.
```
{
	"compileOnSave": false,
	"compilerOptions": {
		"outDir": "./dist/out-tsc",
		"sourceMap": true,
		"declaration": false,
		"moduleResolution": "node",
		"emitDecoratorMetadata": true,
		"experimentalDecorators": true,
		"target": "es5",
		"typeRoots": [
			"node_modules/@types"
		],
		"lib": [
			"es2017",
			"dom"
		]
	}
}
```

### References
[Overview](https://github.com/Microsoft/TypeScript-Handbook/blob/master/pages/tsconfig.json.md)