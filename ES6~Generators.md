# Introduction
Generators are functions which can be exited and later re-entered. Their context (variable binding) will be saved across re-entrances.

Generators are cooperative. which means that it chooses when it will allow an interruption so that it can cooperate with the rest of your program.

Generators are declared using the special `*` keyword right after the word `function`.

### References
* [http://2ality.com/2015/03/es6-generators.html](http://2ality.com/2015/03/es6-generators.html)
***
<br />







# yield / *yield
The `yield` expression is used to pause the function and give out a value.

The `yield` can take in a value when we restart the function.

The `*yield` is used to delegate to another outside generator function.
***
<br />







# How to run the `function*`
* We first invoke the function and store it in a variable

* The invocation of the function returns an iterable object back

* We can call `next` on this object to take us to the first `yield` point in the function

* This call will give us back an object with the properties of value and done

* The `done` indicates a true/false on whether the function is completed

* We can continue iterating through this untill we are done or stop at any point
***
<br />







# Examples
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
