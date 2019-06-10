### Iterables
Iterables are data structures which provide a mechanism to access its elements in a sequential manner. JavaScript provides _**array**_, _**maps**_, _**sets**_ and _**string**_ with an _**iterable**_ property, plain objects do not have this by default.

An object is considered _**iterable**_ if it implements the method named _**Symbol.iterator**_. The result of _**obj[Symbol.iterator]**_ is called an _**iterator**_. It handles the further iteration process.

The _**Symbol.iterator**_ method is called automatically by **`for..of`**, but we also can do it directly. Loops like **`for...of`** have a built-in mechanism to consume iterables until the _**done**_ value evaluates to true.


### Iterator
An iterator moves over the data structure and provides the elements sequentially.

It is an object with a function named _**next**_ that returns an object which contains a _**value**_ and a _**done**_ property.

The _**value**_ indicates the current data value pointed by the iterator and _**done**_ is a boolean that tells us if the iterator has reached the last element in the data structure.

```JavaScript
let arr = [8000, 8001, 8002];

// Iterate over the object for values automatically
for (let val of arr) {
    console.log(value);
}

// Iterate over the object for values manually
let iterator = arr[Synmbol.iterator]();
console.log(iterator.next()); // { done: false, value: 8000 }
console.log(iterator.next()); // { done: false, value: 8001 }
console.log(iterator.next()); // { done: false, value: 8002 }
console.log(iterator.next()); // { done: true, value: undefined }
```

<br />