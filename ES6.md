# New Syntax
#### let, const and Block Scoping

<br />

### Arrow Functions
The **arrow functions**, also known as **fat arrow functions**, are a concise way to write function expressions.

* `this` is bound lexically, meaning that fat arrow functions don’t have their own `this` and that `this` refers to the parent scope. The complete list of variables whose values are determined lexically is: `arguments`, `super`, `this`, `new.target`
* It can’t be used as constructors or generators. Normal functions support `new` via the internal method `[[Construct]]` and the property `prototype`. Arrow functions have neither, which is why `new (() => {})` throws an error.
* There’s no `arguments` variable available with arrow functions.

Apart from that, there are no observable differences between an arrow function and a normal function. For example, `typeof` and `instanceof` produce the same results:
```JavaScript
> typeof (() => {})
'function'
> () => {} instanceof Function
true

> typeof function () {}
'function'
> function () {} instanceof Function
true
```

<br />

### Default Function Parameters

<br />

### Rest and Spread
Rest refers to gathering up parameters and putting them all into single array.

Spread refers to spliting out the elements of an array/object or even a string.

<br />

### for...of loop
```JavaScript
var categories = ['hardware', 'software', 'vaporware'];
for(let item of categories){
	console.log(item);
}
```

<br />

### Template Literals

<br />

### Tag literal
```JavaScript
function processInvoice(segments, ...values){
	console.log(segments);
	console.log(values);
}
let invoiceNum = '1350';
let amount = '2000';
processInvoice `Invoice: ${invoiceNum} for ${amount}`;
// ['Invoice: ', ' for ', '']
// [1350, 2000]
```

<br />

### Destructuring
```JavaScript
let count = 0;
for(let [a, b] of [[5, 10]]){
	console.log(a, b); // 5, 10
	count++;
}
console.log(count); // 1
```
***
<br />






# Modules
With ES2015 (ES6), we get built-in support for modules in JavaScript. Like with CommonJS, each file is its own module.

Each module is a piece of code that is executed once it is loaded and executed in `strict` mode by default.

To make objects, functions, classes or variables available to the outside world it’s as simple as exporting them and then importing them where needed in other files. A module can export multiple things and have only one `default` export.

Module import and export are hoisted. They have a static structure: what is imported and exported cannot be changed at runtime. The import and export statements have no dynamic parts (no variables etc. are allowed) and never nested inside a condition.


## Exporting
You can export members one by one. What’s not exported won’t be available directly outside the module:
```JavaScript
export const myNumbers = [1, 2, 3, 4];
const animals = ['Panda', 'Bear', 'Eagle']; // Not available directly outside the module

export function myLogger(){
	console.log(myNumbers, animals);
}

export class Alligator{
	constructor(){
		// ...
	}
}
```

Or you can export desired members in a single statement at the end of the module:
```JavaScript
export { myNumbers, myLogger, Alligator };
```

#### Exporting with alias
You can also give an aliases to exported members with the `as` keyword:
```JavaScript
export { myNumbers, myLogger as Logger, Alligator };
```

#### Default export
You can define a default export with the `default` keyword:
```JavaScript
export default function myLogger(){
	console.log(myNumbers, pets);
}
```


## Importing
Importing is also very straightforward, with the `import` keyword, members to be imported in curly brackets and then the location of the module relative to the current file:
```JavaScript
import { myLogger, Alligator } from 'app.js';
```

#### Importing with alias
You can also alias members at import time:
```JavaScript
import myLogger as Logger from 'app.js';
```

#### Importing all exported members
You can import everything that’s imported by a module like this:
```JavaScript
import * as Utils from 'app.js';
```
This allows you access to members with the dot notation:
```JavaScript
Utils.myLogger();
```

#### Importing a module with a default member
You import the default member by giving it a name of your choice. In the following example `Logger` is the name given to the imported default member:
```JavaScript
import Logger from 'app.js';
```
And here’s how you would import non-default members on top of the default one:
```JavaScript
import Logger, { Alligator, myNumbers } from 'app.js';
```


## Example
```JavaScript
//------ lib.js ------
export let counter = 3;
export function incCounter() {
	counter++;
}
```
```JavaScript
//------ main1.js ------
import { counter, incCounter } from './lib';

// The imported value `counter` is live
console.log(counter); // 3
incCounter();
console.log(counter); // 4

// The imported value can’t be changed
counter++; // TypeError
```
***
<br />






# Iterators
A value is considered `iterable` if it has a method whose key is the `Symbol.iterator` that returns a so-called `iterator`. The `iterator` is an object that returns values via its method `next()`. We say: it enumerates items, one per method call.

```JavaScript
let arr = [8000, 8001, 8002];
let it = arr[Synmbol.iterator]();
console.log(it.next()); // { done: false, value: 8000 }
console.log(it.next()); // { done: false, value: 8001 }
console.log(it.next()); // { done: false, value: 8002 }
console.log(it.next()); // { done: true, value: undefined }
```
***
<br />






# Generators
Functions that can return multiple values at different time interval, as per the user demands and can manage its internal state are generator functions. A function becomes a GeneratorFunction if it uses the `function*` syntax.

Generators functions can be exited and later re-entered. Their context (variable binding) will be saved across re-entrances.

Calling generator function does not execute its body. Instead, you get a iterator object, with which you can control the execution of the body. The pause and resume are done using `yield` & `next`.

The method call `iterator.next()` continues execution until the next `yield`.

### References
* [http://2ality.com/2015/03/es6-generators.html](http://2ality.com/2015/03/es6-generators.html)


## yield / *yield
The `yield` expression is used to pause the function and give out a value. The `yield` can take in a value when we restart the function. The `*yield` is used to delegate to another outside generator function.

Once paused on a `yield` expression, the generator's code execution remains paused until the generator's `next()` method is called. Each time the generator's `next()` method is called, the generator resumes execution and return the iterator result.


## How to run the `function*`
* We first invoke the function and store it in a variable
* The invocation of the function returns an `iterable` object back
* We can call `next` on this object to take us to the first `yield` point in the function
* This call will give us back an object with the properties of value and done
* The `done` indicates a true/false on whether the function is completed
* We can continue iterating through this untill we are done or stop at any point


## Examples
```JavaScript
function* foo(){
	let x = yield 'Please give me a value of x';
	console.log(x); // 8

	let y = yield 'Please give me a value of y';
	console.log(y); // 17

	let z = yield 'Please give me a value of z';
	console.log(z); // 25

	return (x + y + z);
}

// return a iterable object and store in generatingFoo
let generatingFoo = foo();

// {value: "Please give me a value of x", done: false}
generatingFoo.next();

// Store the result you pass in into x
// {value: "Please give me a value of y", done: false}
generatingFoo.next(8);

// Store the result you pass in into y
// {value: "Please give me a value of z", done: false}
generatingFoo.next(17);

// Store the result you pass in into z
// {value: 50, done: true}
generatingFoo.next(25);
```


```JavaScript
function request(url){
	makeAjaxCall(url, function(response){
		it.next(response);
	})
}

function* main(){
	var result1 = yield request('http://some.url.1');
	var data = JSON.parse(result1);

	var resulr2 = yield request('http://some.url.2?id=' + data.id);
	var resp = JSON.parse(result2);

	console.log('The value you asked for: ' + resp.value);
}

var it = main();
it.next(); // Get it all started
```
***
<br />






# Async and Await
Async/Await is special syntax to work with promises in a more comfort fashion which is surprisingly easy to understand and use.

Async keyword is used to define an asynchronous function.

Await keyword is used to pause async function execution until a Promise is fulfilled, that is resolved or rejected, and to resume execution of the `async` function after fulfillments. When resumed, the value of the `await` expression is that of the fulfilled `Promise`.

#### Key points:
* Functions with the async keyword will always return a promise that will either resolve to the value X or throw an error.
* Await can only be used inside and async function.
* Multiple awaits will always run in sequential order under a same function.
* If a promise resolves normally, then await promise returns the result. But in case of a rejection it throws the error, just if there were a throw statement at that line.

```JavaScript
async function asyncFunction() {
    const promise = new Promise((resolve, reject) => {
        setTimeout(() => resolve("i am resolved!"), 1000)
    });

    const result = await promise; 
    // wait till the promise resolves (*)

    console.log(result); // "i am resolved!"
}

asyncFunction();
```

Async functions are a syntax sugar to improve the language-level model for writing asynchronous code. Async functions are built on top of ECMAScript 6 features like generators.
***
<br />






# Proxy API
The Proxy object is used to define custom behavior for fundamental operations (e.g. property lookup, assignment, enumeration, function invocation, etc).

We use proxies for the intention of blocking direct access to the target function or object.

There are 3 key terms we need to define before we proceed:
* **handler** — the placeholder object which contains the trap(s)
* **traps** — the method(s) that provide property access
* **target** — object which the proxy virtualizes

### References
* [https://hackernoon.com/introducing-javascript-es6-proxies-1327419ab413](https://hackernoon.com/introducing-javascript-es6-proxies-1327419ab413)
* [http://www.zsoltnagy.eu/es6-proxies-in-practice/](http://www.zsoltnagy.eu/es6-proxies-in-practice/)



## Traps
The proxy object has some traps, handling the access of the target. The traps are the same as the methods used in the Reflect API.
* apply
* construct
* defineProperty
* deleteProperty
* get
* getOwnPropertyDescriptor
* getPrototypeOf
* has
* isExtensible
* ownKeys
* preventExtensions
* set
* setPrototypeOf



## Examples
#### Value validations
```JavaScript
let validator = {
	set : (target, prop, value, receiver)=>{
		if(prop==='age'){
			if(!Number.isInteger(value)){
				throw new TypeError('The age is not integer');
			}
			if(value >= 150){
				throw new RangeError('The age seems invalid');
			}
		}
		target[prop] = value;
		return true;
	}
};
let person = {
	name: 'Rohit'
};
let proxy = new Proxy(person, validator);
console.log(proxy.name); // Rohit
proxy.age = 100;
console.log(proxy.age); // 100
proxy.age = 'young'; // The age is not integer
proxy.age = 300; // The age seems invalid
```

#### Value correction

#### Property lookup extensions
```JavaScript
let handler = {
	get : (target, prop, receiver)=>{
		return (prop in target) ? target[prop] : `Prop doesn't exist`;
	}
};
let obj = {
	name: 'Rohit'
};
let proxy = new Proxy(obj, handler);
console.log(proxy.name); // Rohit
console.log(proxy.salary); // Prop doesn't exist
```

#### tracing property accesses

#### revocable references

#### implementing the DOM in javascript
