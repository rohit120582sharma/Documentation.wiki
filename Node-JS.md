# Introduction
Node JS is an open source runtime environment to develop server-side and networking applications. It is not a Framework or Web Framework. It is not a Language.

Node JS uses Google JavaScript V8 engine to execute code. V8 Engine is completely written in C++ Language.

Node JS provides an `event-driven` architecture and `non blocking I/O` that is optimized and scalable.

Node JS is not for `Multi-Threaded` applications. It follows `Single Thread with Event Loop` architecture.

Node JS is the cross-platform environment and can run on OS X, Windows, Linux, and IBM etc.

Similar to Java Servlet or PHP page, a Node JS application can contain logic to interpret and respond to an HTTP request.

### References
* [Node JS - Journal Dev](https://www.journaldev.com/node-js/)
***








# Features of Node JS
## Node Modules
Node JS is a more modular platform.

Node programs can be organized in modules. Each and every functionality is divided and implemented by a separate module. A module is a reusable block of code. It not only encapsulates code but it makes sure that the code that's in the module doesn't accidentally or unintentionally affect the rest of the code in the application.

A module is a file that exports a scope using `module.exports` that may contain (public) functions and shared objects.

Modules are imported through the `require()` function. It is similar to `import` statement in Java Programming language.

Node JS Modules are cached once they are loaded into the application for the first time. Multiple calls to load a module may not cause the module code to be executed multiple times.

Node JS has thousands of thousands of modules to develop a wide variety of server-side applications.



## Non-blocking or Asynchronous IO
Node JS supports Non-blocking IO. It uses Asynchronous IO Model to interact with File system or to do Socket communication or network communication.

Asynchronous IO Model means if IO processing is taking more time to read a big file, or make a large query against a database, or wait for any stream of data to fully transmit; then it permits other processing to continue before the transmission has finished.



## Event-Driven Asynchronous Platform
Node JS does not follow `Multi-Thread` architecture. It follows `Single-Thread with Event Loop` architecture to interact or handle requests. It serves any number of requests without any issues.

Node JS does NOT need to handle pooling of requests to a set of threads. That’s why it has less overhead to handle multiple requests concurrently.



## Creating Servers
Node JS Platform has some built-in API to develop or create HTTP Server, DNS Server, TCP Server etc very easily or quickly.
***








# Node JS Architecture
Node JS Platform uses `Single Threaded Event Loop` architecture to handle multiple concurrent clients.

Before discussing `Single Threaded Event Loop` architecture, first we will go through famous `Multi-Threaded Request-Response` architecture.



## Traditional Web Application Processing Model
Any Web Application developed without Node JS, typically follows `Multi-Threaded Request-Response` model. Simply we can call this model as `Request/Response Model`.

A client sends a request to the server, then the server does some processing based on clients request, prepare a response and send it back to the client.

This model uses HTTP protocol. As HTTP is a Stateless Protocol.

Processing Steps:
* Clients Send request to Web Server.
* Web Server internally maintains a Limited Thread pool to provide services to the Client Requests.
* Web Server is infinite Loop and waiting for Client Incoming Requests
* Web Server receives those requests:
    * Web Server pickup one Client Request
    * Pick up one Thread from Thread pool
    * Assign this Thread to Client Request
    * This Thread will take care of reading Client request, processing Client request, performing any Blocking IO Operations (if required) and preparing Response
    * This Thread sends prepared response back to the Web Server
    * Web Server in-turn sends this response to the respective Client

This model creates one Thread per Client request. If more clients requests require Blocking IO Operations, then almost all threads are busy in preparing their responses. Then remaining clients Requests should wait for longer time.



## Single Threaded Event Loop
Node JS follows `Single Threaded with Event Loop` Model. Node JS processing model mainly based on Javascript Event based model with Javascript callback mechanism.

Processing Steps:
* Clients Send request to Web Server.
* Node JS Web Server internally maintains a Limited Thread pool to provide services to the Client Requests.
* Node JS Web Server receives those requests and places them into a Queue. It is known as `Event Queue`.
* Node JS Web Server internally has a Component, known as `Event Loop`. It uses an indefinite loop to receive requests and process them. Event Loop uses Single Thread only. It is main heart of Node JS Platform Processing Model.
* Even Loop checks any Client Request is placed in Event Queue. If no, then wait for incoming requests for indefinitely.
* If yes, then pick up one Client Request from Event Queue:
    * Starts to process that Client Request
    * If that Client Request Does Not require any Blocking IO Operations, then process everything, prepare a response and send it back to the client.
    * If that Client Request requires some Blocking IO Operations like interacting with Database, File System, External Services then it will follow different approach
        * Checks Threads availability from Internal Thread Pool
        * Picks up one Thread and assign this Client Request to that thread.
        * That Thread is responsible for taking that request, process it, perform Blocking IO operations, prepare response and send it back to the Event Loop
        * Event Loop, in turn, sends that Response to the respective Client

Even though our Node JS Application receives more and more Concurrent client requests, there is no need of creating more and more threads, because of the Event loop.

Node JS application uses fewer Threads so that it can utilize only fewer resources or memory.

<div align='center'>
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/NodeJS-Single-Thread-Event-Model.png">
</div>
***








# Modules, Exports, and Require
The main object exported by the `require` module is a function. When Node invokes that `require()` function with a local file path as the function’s only argument, Node goes through the following sequence of steps:
* **Resolving**: To find the absolute path of the file.
* **Caching**: It checks whether the module is in the cache already - if so, it returns the exports object. Otherwise, it creates a new module for the file and saves it to the cache. So that when we require this file again, we don’t go over all the steps another time.
* **Loading**: To load the contents and determine the type of the file content.
* **Wrapping**: To give the file its private scope. This is what makes both the `require` and `module` objects local to every file we require. This is why you can access the global-like variables like `require` and `module`. It also ensures that your variables are scoped to your module rather than the global object.
* **Evaluating**: This is what the VM eventually does with the loaded code.

The `module.exports` object in every module is what the `require` function returns when we require that module.

In any module, The `exports` is a special object. The exports variable inside each module is just a reference to `module.exports` which manages the exported properties. When we reassign the `exports` variable, that reference is lost and we would be introducing a new variable instead of changing the `module.exports` object.

The whole process of requiring/loading a module is synchronous.

```JavaScript
var greetModule = require('./greet');
/*
* It wraps 'greet.js' code into a wrapper function and passes this wrapped code to V8 engine for compiling
* Require function returns <module.exports> an empty object
*/
.
.
.
function(exports, require, module, __filename, __dirname) {
	// greet.js code
	var name = '';
	module.exports = {
		setName: function(val){
			name = val;
		},
		greet: function(){
			console.log('Hello ' + name + '!');
		}
	};
}
fn(module.exports, require, module, filename, dirname);
return module.exports;
```
***








# Events and Event Emitter
Something that has happened in our app that we can respond to is called `Event` and the code that responds to an event is called `Event Listener`.

Node JS Platform follows `Events Driven Programming` model. It follows `Observer Design Pattern` to handle events. In Node JS applications, every operation generates an event. And it has some Event Handlers to handle those events.

Node JS Platform uses the following two components to take of events:
* **EventEmitter class** - Node JS `events` module has one and only one class to handle events: `EventEmitter` class. EventEmitter class is responsible to generate events. Generating events is also known as Emitting.
* **JavaScript Callback functions** - JavaScript Callback functions are responsible to handle them.

Process steps:
* When Node JS application starts or ends an operation, EventEmitter class generates events and places them into Event Queue.
* Event Queue maintains a Queue of Events.
* Event Loop continuously waits for new events in Event Queue. When it finds events in Event Queue, it pulls them and try to process them. If they require IO Blocking operations or long waiting tasks, then assigns respective Event Handlers to handle them.
* Event Handlers are JavaScript Asynchronous Callback Functions. They are responsible to handle events and return results to Event Loop.
* Event Loop will prepare results and send them back to the Client.

```JavaScript
var events = require('events');
var eventsEmitter = new events.EventEmitter();

eventsEmitter.on('mobileon', (data)=>{
	console.log(data);
});
eventsEmitter.emit('mobileon');
```
***








# HTTP Server
An HTTP server caters to client requests and sends the appropriate response.

Like some Node modules for example `npm`, `fs` etc., Node JS `http` module is also part of basic Node JS Platform. We don’t need to do anything to setup Node JS HTTP module.

We just need to import `http` module and start writing some code to develop HTTP server.

To handle or provide services to client requests, we use some Routings.

**Serialize**: translating an object into a format that can be stored or transferred. JSON, XML, CSV, and others are popular ways to serialize the data.

**Deserialize**: It is opposite; converting the format back into an object.

**Routing**: Mapping Http requests to content whether actual files that exist on the server or not.

```JavaScript
var http = require('http');
var fs = require('fs');
var port = 3000;

var server = http.createServer(function(request, response){
	/* ----------------------------
	Routing
	---------------------------- */
	if(request.url === '/'){
		fs.createFileStrem(`${__dirname}/index.html`).pipe(response);
	}else if(request.url === '/api'){
		var obj = {
			firstName: 'Rohit',
			lastName: 'Sharma'
		};
		response.writeHead(200, {'Content-Type':'application/json'});
		response.write(JSON.stringify(obj));
		response.end();
	}else{
		response.writeHead(400, {'Content-Type': 'text/plain'});
		response.write('No page available');
		response.end();
	}
});
server.listen(port, function(){
	console.log('Server running on port ' + port);
});
```


