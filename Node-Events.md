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


