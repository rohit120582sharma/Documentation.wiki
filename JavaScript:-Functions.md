# Functional programming
Functional programming is a programming paradigm, meaning that it is a way of thinking about software construction based on some fundamental, defining principles.

Functional programming (often abbreviated FP) is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects. Functional programming is declarative rather than imperative, and application state flows through pure functions.

Functional programming favors:
* Pure functions instead of shared state & side effects
* Immutability over mutable data
* Function composition over imperative flow control
* Declarative rather than imperative

<br />





# First class function
A function is an object in JavaScript. It is a special object which has some default properties like name, code, and `bind()`, `call()`, `apply()` methods etc.

Everything you can do with other types, you can do with functions. Asign them to variables, pass them around, create them on the fly.

<br />





# this
Each time a function is invoked, a new execution context is created which gets the `this` property—a variable with the value of the object that invokes the function where this is used.

The `this` keyword gets automatically defined in the scope of every function and it’s binding happens in three ways — default, implicit and explicit.

The `this` keyword used on the global object or within a free function is bound to the window object at call time. Note that in strict mode, this holds the value of `undefined` in global functions and anonymous functions that are not bound to any object.

The `this` keyword used inside a constructor is bound to the object created in the background by JS when you use the `new` keyword to instantiate an object.

The `this` keyword within methods is bound to what is to the left of the call time dot upon invocation of the method.

The `this` property is most misunderstood when used in a borrowing method, a callback function, closure-an inner function, and a method that is assigned to a variable. By setting this value explicitly, these problems can be solved.

The `call`, `apply`, and `bind` methods are function's methods for setting the `this` value explicitly. Use `bind()` when you want that function to later be called with a certain context, useful in events. It returns a new function. Use `call()` or `apply()` when you want to invoke the function immediately, and modify the context.

<br />





# Closures
Each function is a **closure** in JavaScript.

A **closure** consists of the function and the environment in which the function was created. In other words, A **closure** is the combination of a function and the scope object (the lexical environment) in which it was created.

With respect to an inner-function, a closure is an inner-function that has access to the outer (enclosing) function’s variables—scope chain. The closure has access to three scopes from scope chains: own scope(variables defined between its curly brackets), outer-function’s variables, and the global variables.

Scope objects form a chain called the scope chain, similar to the prototype chain used by JavaScript's object system.

### Cons
* Whenever JavaScript executes a function, a `scope` object is created to hold the local variables created within that function. It is initialised with any variables passed in as function parameters. Normally JavaScript's garbage collector would clean up the `scope` object created for outer-function, but if the returned inner-function maintains a reference back to that `scope` object. Then, the `scope` object will not be garbage-collected until there are no more references to the inner-function that outer-function returned.

### Pros
* Closures have access to the outer function’s variable even after the outer function returns.
* Closures are the primary mechanism used to enable data privacy. When closures are used for data privacy, the enclosed variables are only in scope within the containing (outer) function.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/image1.png">
<br>
</div>

<br />





# Currying
Currying is a process in functional programming in which we can transform a function with multiple arguments into a sequence of nesting functions each taking a single argument of the function.

In other words, when a function, instead of taking all arguments at one time, takes the first one and return a new function that takes the second one and returns a new function which takes the third one, and so forth, until all arguments have been fulfilled.

The arguments are kept "alive"(via closure) and all are used in execution when the final function in the currying chain is returned and executed.

Currying doesn’t call a function. It just transforms it.

Why it’s useful ?
* Currying helps you to avoid passing the same variable again and again.
* It helps to create a higher order function. It extremely helpful in event handling.
* Little pieces can be configured and reused with ease.

The curried effect can be achieved by some below ways:
* By Closures
	```JavaScript
	function greet(greeting){
		return function(name){
			console.log(greeting + ' ' + name);
		}
	}
	var greetRohit = greet('Hi');
	greetRohit('Rohit');
	```

* By binding some of the arguments to the first function invoke, so that those values are fixed for the next invocation.
	```JavaScript
	function greet(greeting, name){
		console.log(greeting + ' ' + name);
	}
	var greetRohit = greet.bind(this, 'Hi');
	greetRohit('Rohit');
	```

<br />





# Function Composition
Function composition is the process of combining two or more functions to produce a new function. Composing functions together is like snapping together a series of pipes for our data to flow through.

```
const compose = (...fns) => (val) => fns.reduce((v, f) => f(v), val);
const fn1 = s => s.toLowerCase();
const fn2 = s => s.split('').reverse().join('');
const fn3 = s => `${s}!`;

const resultFun = compose(fn1, fn2, fn3);
const result = resultFun('Time');
console.log(result);
```

<br />





# Callback
A function you give to another function, to be run when the other function is finished.

<br />

