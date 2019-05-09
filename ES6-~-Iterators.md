A value is considered _**iterable**_ if it has a method whose key is the _**Symbol.iterator**_ that returns a so-called _**iterator**_. The _**iterator**_ is an object that returns values via its method _**next()**_. We say: it enumerates items, one per method call.

```JavaScript
let arr = [8000, 8001, 8002];
let it = arr[Synmbol.iterator]();
console.log(it.next()); // { done: false, value: 8000 }
console.log(it.next()); // { done: false, value: 8001 }
console.log(it.next()); // { done: false, value: 8002 }
console.log(it.next()); // { done: true, value: undefined }
```

<br />