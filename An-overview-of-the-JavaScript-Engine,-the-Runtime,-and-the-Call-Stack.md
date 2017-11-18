## JavaScript Engine
There are actually several different implementations of JavaScript engines but by far the most popular version is Google Chrome’s V8 engine (which is not limited to the browser but also exists in the server via NodeJS).

The Engine consists of two main components:
* _**Memory Heap**_ — this is where the memory allocation happens
* _**Call Stack**_ — this is where your stack frames are as your code executes

![JavaScript Engine inside](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/javascript_engine.png)





## The Runtime
There are APIs in the browser that have been used by almost any JavaScript developer out there (e.g. `setTimeout`). Those APIs, however, are not provided by the Engine.

We have those things called Web APIs which are provided by browsers, like the DOM, AJAX, setTimeout and much more.

![Runtime](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/runtime.png)





## The Call Stack
JavaScript engine's job is to go through all the lines of JavaScript in an application and process them one at a time which means that JavaScript is single-threaded. So if you’re running a line of JavaScript that happens to take a long time to return, then all the code after that will be blocked.

JavaScript engine uses a **`call stack`** to know and process a single line of JavaScript at a time. You can think of a call stack like entering an elevator — the first person who enters the elevator is the last person to exit the elevator, whereas the last person to enter is the first to exit.

```JavaScript
/* Within main.js */

var firstFunction = function(){
	console.log("I'm first!");
};
var secondFunction = function(){
	firstFunction();
	console.log("I'm second!");
};
secondFunction();

/* Results:
* => I'm first!
* => I'm second!
*/
```




## Concurrency & the Event Loop
JavaScript provides a mechanism to avoid blocking code via **`asynchronous callback`** functions.

An asynchronous callback function is just like any other function you’re used to writing in JavaScript, with the added caveat that it doesn’t get executed till later.

JavaScript’s **`setTimeout`** function is an example of asynchronous callback functions.

```JavaScript
/* Within main.js */

var firstFunction = function(){
	console.log("I'm first!");
};
var secondFunction = function(){
	setTimeout(firstFunction, 5000);
	console.log("I'm second!");
};
secondFunction();

/* Results:
* => I'm second!
* (And 5 seconds later)
* => I'm first!
*/
```

![Event Loop](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/event_loop.png)

### Event Table
Right after the setTimeout function is executed, something special happens here - the browser places setTimeout’s callback function (in this case, firstFunction) into an **`Event Table`**. Think of the event table as a registration booth: the call stack tells the event table to register a particular function to be executed only when a specific event happens.

### Event Queue
When the event does happen, the event table will simply move the function over to the **`Event Queue`**. The beauty of this event queue is that it's simply a staging area for functions waiting to be invoked and moved over to the call stack.

### Event Loop
It is a process that constantly checks whether the call stack is empty, and whenever it’s empty, it checks if the event queue has any functions waiting to be invoked. If it does, then the first function in the queue gets invoked and moved over into the call stack. If the event queue is empty, then this monitoring process just keeps on running indefinitely.





## References
* [https://medium.com/@fay_jai/what-is-the-javascript-event-loop-98707ed20a90](https://medium.com/@fay_jai/what-is-the-javascript-event-loop-98707ed20a90)
* [https://www.youtube.com/watch?v=8aGhZQkoFbQ](https://www.youtube.com/watch?v=8aGhZQkoFbQ)