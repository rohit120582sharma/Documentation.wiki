	+ New Syntax
		+ let, const and Block Scoping
		+ Arrow Functions
		+ Default Function Parameters
		+ Rest and Spread
			+ Rest refers to gathering up parameters and putting them all into single array.
			+ Spread refers to spliting out the elements of an array/object or even a string.
		+ for...of loop
			```JavaScript
			var categories = ['hardware', 'software', 'vaporware'];
			for(let item of categories){
				console.log(item);
			}
			```
		+ Template Literals
			+ Tag literal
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
		+ Destructuring
			```JavaScript
			let count = 0;
			for(let [a, b] of [[5, 10]]){
				console.log(a, b); // 5, 10
				count++;
			}
			console.log(count); // 1
			```
	
	+ Modules and Classes
		+ Module Basic
			+ ES6 modules are stored in files. There is exactly one module per file and one file per module.
			+ Each module is a piece of code that is executed once it is loaded in `strict` mode by default.
			+ A module can export multiple things and have only one `default` export.
			+ A module can import some/all exported properties from other modules. The imports of an ES6 module are live read-only views on the exported entities. That means that the connections to variables declared inside module bodies remain live.
			+ Module import and export are hoisted. They have a static structure: what is imported and exported cannot be changed at runtime. The import and export statements have no dynamic parts (no variables etc. are allowed) and never nested inside a condition.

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
		+ Class Fundamentals
			```JavaScript
				class Task {
				}
				console.log(typeof Task); // function
			```

	+ Iterators, Generators, and Promises
		+ Iterators
			+ Introduction
				+ A value is considered `iterable` if it has a method whose key is the `Symbol.iterator` that returns a so-called `iterator`. The `iterator` is an object that returns values via its method `next()`. We say: it enumerates items, one per method call.
				```JavaScript
					let arr = [8000, 8001, 8002];
					let it = arr[Synmbol.iterator]();
					console.log(it.next()); // { done: false, value: 8000 }
					console.log(it.next()); // { done: false, value: 8001 }
					console.log(it.next()); // { done: false, value: 8002 }
					console.log(it.next()); // { done: true, value: undefined }
				```
		+ Generators
			+ Introduction
				+ Generators are functions which can be exited and later re-entered. Their context (variable binding) will be saved across re-entrances.
				+ Generators are cooperative. which means that it chooses when it will allow an interruption so that it can cooperate with the rest of your program.
				+ Generators are declared using the special * keyword right after the word function.
			+ yield / *yield
				+ The `yield` expression is used to pause the function and give out a value.
				+ The `yield` can take in a value when we restart the function.
				+ The `*yield` is used to delegate to another outside generator function.

	+ Arrays and Collections
		+ Array extensions
			+ Array.of()
			+ Array.from
			+ fill()
			+ find()
			+ findIndex()
			+ copyWithin()
			+ entities()
			+ keys()
			+ values()
		+ Map
			+ Map is a data collection type (in a more fancy way — abstract data structure type), in which, data is stored in a form of pairs, which contains a unique key and value mapped to that key. And because of the uniqueness of each stored key, there is no duplicate pair stored.
			+ Map is mainly used for fast searching and looking up data.
			+ `key` and `value` in Map can be in any data type, not limited to only string or integer.
		+ Set
		+ Subclassing

	+ Proxy API
		+ Introduction
			+ The Proxy object is used to define custom behavior for fundamental operations (e.g. property lookup, assignment, enumeration, function invocation, etc).
			+ We use proxies for the intention of blocking direct access to the target function or object.
			+ There are 3 key terms we need to define before we proceed:
				+ handler — the placeholder object which contains the trap(s)
				+ traps — the method(s) that provide property access
				+ target — object which the proxy virtualizes
			+ References
				+ https://hackernoon.com/introducing-javascript-es6-proxies-1327419ab413
				+ http://www.zsoltnagy.eu/es6-proxies-in-practice/
		+ Traps
			+ The proxy object has some traps, handling the access of the target. The traps are the same as the methods used in the Reflect API.
				+ apply
				+ construct
				+ defineProperty
				+ deleteProperty
				+ get
				+ getOwnPropertyDescriptor
				+ getPrototypeOf
				+ has
				+ isExtensible
				+ ownKeys
				+ preventExtensions
				+ set
				+ setPrototypeOf
		+ Examples
			+ Value validations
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
			+ Value correction
			+ Property lookup extensions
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
			+ tracing property accesses
			+ revocable references
			+ implementing the DOM in javascript





# Generators
## Introduction
Generators are functions which can be exited and later re-entered. Their context (variable binding) will be saved across re-entrances.

Generators are cooperative. which means that it chooses when it will allow an interruption so that it can cooperate with the rest of your program.

Generators are declared using the special `*` keyword right after the word `function`.

### References
* [http://2ality.com/2015/03/es6-generators.html](http://2ality.com/2015/03/es6-generators.html)
***
<br />







## yield / *yield
The `yield` expression is used to pause the function and give out a value.

The `yield` can take in a value when we restart the function.

The `*yield` is used to delegate to another outside generator function.
***
<br />







## How to run the `function*`
* We first invoke the function and store it in a variable

* The invocation of the function returns an iterable object back

* We can call `next` on this object to take us to the first `yield` point in the function

* This call will give us back an object with the properties of value and done

* The `done` indicates a true/false on whether the function is completed

* We can continue iterating through this untill we are done or stop at any point
***
<br />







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
