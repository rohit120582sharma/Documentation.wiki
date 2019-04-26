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


