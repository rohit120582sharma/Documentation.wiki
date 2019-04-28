Something that has happened in our app that we can respond to is called _Event_ and the code that responds to an event is called _Event Listener_.

Node JS Platform follows _Events Driven Programming_ model. It follows _Observer Design Pattern_ to handle events. In Node JS applications, every operation generates an event. And it has some Event Handlers to handle those events.

Take Node JS FS(File System) Module. When Node JS application try to open a file, then it generates an event. If it finishes reading data from a file using ReadStream, then it generates another event. If it finishes writing data to a file using WriteStream, then it generates another event. Like this for every action in Node JS Application, it generates an event.

Node JS Platform uses the following two components to take of events:
* **EventEmitter class:** It is responsible to generate events. Generating events is also known as *Emitting*. That’s why this class name is *EventEmitter* as it emits events in Node JS Platform.
* **Java Script Callback functions:** These are responsible to handle them.

Process steps:
* When Node JS application starts or ends an operation, _EventEmitter_ class generates events and places them into _Event Queue_.
* _Event Queue_ maintains a queue of events.
* _Event Loop_ continuously waits for new events in _Event Queue_. When it finds events in Event Queue, it pulls them and try to process them. If they require IO Blocking operations or long waiting tasks, then assigns respective Event Handlers to handle them.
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