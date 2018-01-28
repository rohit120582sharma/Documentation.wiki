## Introduction
JavaScript has a prototype-based inheritance mechanism.

Inheritance is a programming paradigm where objects (or Classes in some languages) can inherit properties and methods from other objects (or Classes).

Every object in Javascript has a prototype. When a messages reaches an object, JavaScript will attempt to find a property in that object first, if it cannot find it then the message will be sent to the object’s prototype and so on. This works just like single parent inheritance in a class based language.

<br>
<br>

![prototype chain](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/prototype-chain.png)
***






## The prototype property
Every JavaScript function has a special property called `prototype`.

`prototype` property which is an empty object by default.

The `prototype` property is used primarily for inheritance; you add methods and properties on a function’s `prototype` property to make those methods and properties available to instances of that function.

When a function is used as a constructor and called with the `new` keyword. It creates an instance object with `__proto__` property which ponits to function’s `prototype` object. So `prototype` property is used to build `__proto__` when the function happens to be used as a constructor with the `new` keyword.

`prototype` property is not enumerable.
***






## The __proto__ object
To understand prototype chains in JavaScript there is nothing as simple as the `__proto__` property.

The `__proto__` is the actual object that is used in the lookup chain to resolve variables or methods. It is a property that all objects have. This is the property which is used by the JavaScript engine for inheritance.
***






## Object.create
`Object.create` is an awesome utility for prototype creation.

It creates a new object having `__proto__` property which points to the first argument (passed object). If the first argument is null, then it creates a new object where `__proto__` points to an empty object.

```JavaScript
// Polyfill to get support in older browser where this feature is not supported
if(!Object.create){
	Object.create = function(prototypeRef){
		function TempFun(){
		}
		TempFun.prototype = prototypeRef || {};
		return new TempFun();
	}
}

// Super class
function Shape(name){
	this.name = name;
}
Shape.prototype.getName = function(){
	console.log('The shape name is : '+ this.name);
}

// Sub Class
function Rectangle(name){
	Shape.call(this, name);
}

// Inheritance
Rectangle.prototype = Object.create(Shape.prototype);
Rectangle.prototype.constructor = Rectangle;

// Creation of an instance object
var rect = new Rectangle('Rect Rohit');
rect.getName(); // output: 'The shape name is : Rect Rohit';
```
***






## Constructor Functions
A normal function that is used to construct objects and you use the `new` keyword to call the constructor.

When you call a function with new, following things happen under the hood:
* Creates a new (empty) object
* Gets the prototype of the constructor function and sets it as the prototype of the new object
* Invoke the constructor function which creates a new execution context along with `this` property
* Set new object as a value of `this` property
* Execute all statements line by line from the function
* Returns the new object

```javascript
function Point(x, y) {
	this.x = x;
	this.y = y;
}
Point.prototype.dist = function () {
	return Math.sqrt((this.x*this.x) + (this.y*this.y));
};
Point.prototype.toString = function () {
	return "(" + this.x + ", " + this.y + ")";
};

var point_1 = new Point(2, 3);

console.log(point_1.dist()); // output: 3.605551275463989
console.log(point_1.toString()); // output: (2, 3)

console.log(point_1.__proto__ === Point.prototype); // output: true
```
***






## ES6 class
JavaScript class is (mostly) just syntactical sugar for prototypes, which are very different from traditional classes.

```JavaScript
// super class
class Person{
	constructor(firstname, lastname){
		this.firstname = firstname;
		this.lastname = lastname;
	}
	getFullName(){
		console.log(this.firstname + ' ' + this.lastname);
	}
}

// sub class with inheritance
class Manager extends Person{
	constructor(firstname, lastname){
		super(firstname, lastname);
	}
}

// creation of an instance object
var jack = new Manager('Jack', 'Rechel');
jack.getFullName();
```