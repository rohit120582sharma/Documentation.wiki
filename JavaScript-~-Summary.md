# Core concepts
## Scope / Execution Context
Whenever any code is run in JavaScript, it is run inside an `Execution Context`. In other words, every time a function is invoked, a new execution context is created for that function and put on top of the `Call Stack`.

It is read-only and exposed as `[[Scope]]` by browser.

Every `Execution Context` has its own:
* **Local scope** - All variables and functions declared in the function's body are stored here. It is also called `Variable environment`.
* **Outer scope** - A reference to an outer scope based on function position in the code. It is also called `Lexical environment`. In other words, the `scope chain` is created which is used to resolve variables.
* **this** - target object which is a context
<br>







## Closures
A closure is an inner function that has access to the outer (enclosing) function’s variables—scope chain. Closures have access to the outer function’s variable even after the outer function returns. Closures are the primary mechanism used to enable data privacy.
<br>
<br>
<br>







## `this` property
Each time a function is invoked, a new execution context is created which gets the `this` property. It refers the object that invokes the function.

When a function is used as a constructor and called with the `new` keyword. Then it creates a new instance object and `this` refers to that.
<br>
<br>
<br>







## Prototype chain
JavaScript has a prototype-based inheritance mechanism where objects (or Classes in some languages) can inherit properties and methods from other objects (or Classes).

### Prototype property
Every JavaScript function has a special property called `prototype` which is an empty object by default.

The prototype property is used primarily for inheritance; you add methods and properties on a function’s prototype property to make those methods and properties available to instances of that function.

When a function is used as a constructor and called with the `new` keyword. Then it creates a new instance object with `__proto__` property which points to function’s prototype object.

The `__proto__` is the actual object that is used in the lookup chain to resolve variables or methods.

***









# Object-Oriented JavaScript
## Object Decorator Pattern
## Functional Class
## Prototypal Class
## Pseudoclassical Pattern