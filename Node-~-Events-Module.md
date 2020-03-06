Something that has happened in our app that we can respond to is called **Event** and the code that responds to an event is called **Event Listener**.

Node.js Platform follows **Events Driven Programming** model. It follows **Observer Design Pattern** to handle events. In Node.js applications, every operation generates an event. And it has some Event Handlers to handle those events.

Take Node.js FS(File System) Module. When the Node.js application tries to open a file, then it generates an event. If it finishes reading data from a file using ReadStream, then it generates another event. If it finishes writing data to a file using WriteStream, then it generates another event. Like this for every action in Node.js application, it generates an event.

Node.js Platform uses the following two components to take of events:
* **EventEmitter class:** It is responsible to generate events. Generating events is also known as `Emitting`. That’s why this class name is `EventEmitter` as it emits events in the Node.js Platform.
* **Java Script Callback functions:** These are responsible to handle them.

Process steps:
* When Node.js application starts or ends an operation, **EventEmitter** class generates events and places them into **Event Queue**.
* **Event Queue** maintains a queue of events.
* **Event Loop** continuously waits for new events in **Event Queue**. When it finds events in **Event Queue**, it pulls them and tries to process them. If they require IO Blocking operations or long waiting tasks, then assign respective **Event Handlers** to handle them.
* **Event Handlers** are JavaScript Asynchronous Callback Functions. They are responsible to handle events and return results to Event Loop.
* **Event Loop** will prepare results and send them back to the Client.

```JavaScript
var events = require('events');
var eventsEmitter = new events.EventEmitter();

eventsEmitter.on('mobileon', (data)=>{
	console.log(data);
});
eventsEmitter.emit('mobileon');
```