Functions that can return multiple values at different time interval, as per the user demands and can manage its internal state are _**generator**_ functions. A function becomes a _**Generator**_ Function if it uses the _**function***_ syntax.

Generators functions can be exited and later re-entered. Their context (variable binding) will be saved across re-entrances.

Calling generator function does not execute its body. Instead, you get a _**iterator**_ object, with which you can control the execution of the body. The pause and resume are done using _**yield**_ & _**next**_.

The method call _**iterator.next()**_ continues execution until the next _**yield**_.

#### References
* [http://2ality.com/2015/03/es6-generators.html](http://2ality.com/2015/03/es6-generators.html)

<br />



### yield / *yield
_**Yield**_ is a special keyword that appears only inside _**generator**_ functions. It is often proceeded by a function call that returns a _**promise**_.

The _**yield**_ expression is used to pause the function and give out a value. The _**yield**_ can take in a value when we restart the function. The _**yield**_ is used to delegate to another outside _**generator**_ function.

Once paused on a _**yield**_ expression, the generator's code execution remains paused until the generator's _**next()**_ method is called. Each time the generator's _**next()**_ method is called, the generator resumes execution and return the iterator result.

<br />



### How to run the `function*`
* We first invoke the function and store it in a variable
* The invocation of the function returns an _**iterable**_ object back
* We can call _**next**_ on this object to take us to the first _**yield**_ point in the function
* This call will give us back an object with the properties of value and done
* The _**done**_ indicates a true/false on whether the function is completed
* We can continue iterating through this until we are done or stop at any point

<br />



### Examples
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

<br />