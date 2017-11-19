## Introduction
Reactive programming combines methods and concepts of functional programming techniques to give new approach to asynchronous programming.

RxJs stands for Reactive Extensions for Javascript.

RxJS is a library for reactive programming using Observables to make it easier to compose asynchronous or callback-based code.

RxJS is about pushing data to the subscribers over time.


### Reference
* [https://yakovfain.com/category/rxjs/](https://yakovfain.com/category/rxjs/)
* [https://www.youtube.com/watch?v=AslncyG8whg](https://www.youtube.com/watch?v=AslncyG8whg)
* [http://blog.rangle.io/observables-and-reactive-programming-in-angular-2/](http://blog.rangle.io/observables-and-reactive-programming-in-angular-2/)





------------------------------------------------------------------------------------------------
## Setup

You can install Rxjs Library from npm
```console
npm install rxjs
```

To import the entire core set of functionality:
```JavaScript
import Rx from 'rxjs/Rx';
Rx.Observable.of(1,2,3);
```

To import only what you need by patching
```JavaScript
import { Observable } from 'rxjs/Observable';
import 'rxjs/add/observable/of';
import 'rxjs/add/operator/map';

Observable.of(1,2,3).map(x => x + '!!!');
```





------------------------------------------------------------------------------------------------
## Basic Terms
In the reactive style of coding (as opposed to imperative one), the changes in data drive the invocation of your code.

We want to observe data, which means that there is some data producer that can be a server sending data using HTTP or WebSockets, a UI input field where the user enters some data, an accelerometer in a smart phone, et al. An observable is a function (or an object) on the client that gets the producer’s data and pushes them to the subscriber(s). An observer is an object (or a function) that knows how to handle the data elements pushed by the observable.

![basic](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/producer_observable_subscribers.png)

### Hot and cold observables
There are two types of observables: hot and cold. The main difference is that a cold observable creates a data producer for each subscriber, while a hot observable creates a data producer first, and each subscriber gets the data from one producer starting from the moment of subscription.

A cold observable starts producing data when some code invokes a subscribe() function on it. For example, your app may declare an observable providing a URL on the server to get certain products.

A hot observable produces data even if there are no subscribers interested in the data. For example, an accelerometer of your smartphone produces multiple data about the position of your device even if there no app that subscribes to this data.


### The main players of RxJS
#### _Observable_
It is a data stream that pushes data over time. An observable gets data from some data source (a socket, an array, UI events) one element at a time. To be precise, an observable knows how to do three things:
* Emit the next element to the observer
* Throw an error on the observer
* Inform the observer that the stream is over

#### _Observer_
The observer is a consumer of observable values. It is an object/function which knows how to handle the data. An observer object provides up to three callbacks:
* The function to handle the next element emitted by the observable
* The function to handle errors thrown by the observable
* The function to handle the end of stream

#### _Subscriber_
The subscriber connects an observable and observer by invoking the method subscribe() and disconnects them by invoking unsubscribe().

#### _Operator_
It is a function which can be applied to trim values or en-route value transformation

#### _Subject_
Includes both an Observable and Observer(s)





------------------------------------------------------------------------------------------------
## Creating observables
There are different ways to turning a data piece or data source into an Observable.

#### _Observable.from([1,2,3,4,5])_
converts an array or iterable into Observable. You can also use any an iterable data collection or a generator function as an argument of from()

#### _Observable.create(myObserver)_
returns an Observable that can invoke methods on Observer that you will create and supply as an argument

#### _Observable.fromEvent(myInput, 'keyup')_
converts an event into an Observable

#### _Observable.fromPromise(myPromise)_
converts a Promise into an Observable

#### _Observable.of(1,2,3)_
turns the sequence of numbers into an Observable

#### _Observable.range(100)_
returns a sequence of integers (0,1,2,3…) in the specified range

#### _Observable.interval(100)_
returns a sequence of integer (0,1,2,3…) every second

```JavaScript
Rx.Observable.of(1,2,3) 
.subscribe(
    value => console.log(value),			// will be invoked for each element emitted by the observable
    err => console.error(err),				// will be invoked in case of an error 
    () => console.log("Streaming is over")	// will be invoked when the observable stream is over
);
```





------------------------------------------------------------------------------------------------
## Using Observable.create()
An observer is an object that implements one or more of these functions: next(), error(), and complete().

You can create an observable with the method create() passing an argument that will represent an observer. When observable gets created, it doesn’t know yet which concrete object will be provided.

At the time of subscription, we’ll provide a concrete observer to our observable.

```JavaScript
function getObservableBeer(){
	return Rx.Observable.create(observer => {
			const beers = [
				{name: "Stella", country: "Belgium", price: 9.50},
				{name: "Sam Adams", country: "USA", price: 8.50},
				{name: "Bud Light", country: "USA", price: 6.50},
				{name: "Brooklyn Lager", country: "USA", price: 8.00},
				{name: "Sapporo", country: "Japan", price: 7.50}
			];
			beers.forEach( beer => observer.next(beer));
			observer.complete();
		}
	);
}

getObservableBeer()
	.subscribe(
		beer => console.log("Subscriber got " + beer.name),
		error => console.err(error),
		() => console.log("The stream is over")
	);
```





------------------------------------------------------------------------------------------------
## Operators map, filter, and reduce
As the data elements flow from the observable to the observer, you can apply one or more operators, transforming each element prior to supplying it to the observer. Each operator takes an observable as an input, performs its action, and returns a new observable as an output:

![operator](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/operator.png)

Since each operator takes an observable in and creates an observable as its output, operators can be chained so each observable element can go through several transformations prior to being handed to the observer.

### _The map() operator_
The map() operator transforms one value to another. It takes a given value from the observable stream and applies the provided transforming function to it.

![map operator](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/rxjs-map-operator.png)

### _The filter() operator_
The filter() operator takes a function predicate as an argument, which returns true if the emitted value meets the criteria, or false otherwise. Only the values that meet the criteria will make it to the observer.

![filter operator](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/rxjs-filter-operator.png)

### _The reduce() operator_
The operator reduce() that allows you aggregate values emitted by an observable.

![reduce operator](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/rxjs-reduce-operator.png)





------------------------------------------------------------------------------------------------
## Using RxJS Subject
A RxJS Subject is an object that contains the observable and observer(s). This means that you can push the data to its observer(s) using next() as well as subscribe to it. A Subject can have multiple observers, which makes it useful when you need to implement for multi-casting – emit a value to multiple subscribers.
```JavaScript
let orders = new Subject();

let stockExchange = orders.subscribe(
	(order)=>{
		console.log(`Sending to stock exchange`);
	}
);
let tradeCommission = orders.subscribe(
	(order)=>{
		console.log(`Reporting to trade commission`);
	}
);

orders.next(123);
tradeCommission.unsubscribe();
orders.next(456);
```





------------------------------------------------------------------------------------------------
## The flatMap operator
In some cases, you need to treat each item emitted by an observable as another observable. In other words, the outer observable emits the inner observables. Does it mean that we need to write nested subscribe() calls (one for the outer observable and another for the inner one)? No, we don’t. The flatMap() operator takes each item from the outer observable and auto-subscribes to it.

The flatMap() is used to “transform the items emitted by an observable into observables, then flatten the emissions from those into a single observable”.

Since a flatMap() is a special case of map(), you can specify a transforming function while flattening the observables into a common stream.

A use of flatMap() operator is when you need to execute more than one HTTP request, where the result of the first request should be given to the second one.
```JavaScript
this.httpClient
	.get('/customers/123')
	.flatMap(
		(customer)=>{ this.httpClient.get(customer.orderURL); }
	)
	.subscribe(
		(response)=>{ this.order = response; }
	);
```





------------------------------------------------------------------------------------------------
## The switchMap operator

