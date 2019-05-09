With ES2015 (ES6), we get built-in support for modules in JavaScript. Like with _**CommonJS**_, each file is its own module.

Each module is a piece of code that is executed once it is loaded and executed in _**strict**_ mode by default.

To make objects, functions, classes or variables available to the outside world it’s as simple as exporting them and then importing them where needed in other files. A module can export multiple things and have only one _**default**_ export.

_**Module**_ import and export are hoisted. They have a static structure: what is imported and exported cannot be changed at runtime. The import and export statements have no dynamic parts (no variables etc. are allowed) and never nested inside a condition.

<br />



## Exporting
You can export members one by one. What’s not exported won’t be available directly outside the module:

```JavaScript
export const myNumbers = [1, 2, 3, 4];
const animals = ['Panda', 'Bear', 'Eagle']; // Not available directly outside the module

export function myLogger(){
	console.log(myNumbers, animals);
}

export class Alligator{
	constructor(){
		// ...
	}
}
```

Or you can export desired members in a single statement at the end of the module:

```JavaScript
export { myNumbers, myLogger, Alligator };
```

#### Exporting with alias
You can also give an aliases to exported members with the _**`as`**_ keyword:
```JavaScript
export { myNumbers, myLogger as Logger, Alligator };
```

#### Default export
You can define a default export with the _**`default`**_ keyword:
```JavaScript
export default function myLogger(){
	console.log(myNumbers, pets);
}
```

<br />



## Importing
Importing is also very straightforward, with the _**import**_ keyword, members to be imported in curly brackets and then the location of the module relative to the current file:
```JavaScript
import { myLogger, Alligator } from 'app.js';
```

#### Importing with alias
You can also alias members at import time:
```JavaScript
import myLogger as Logger from 'app.js';
```

#### Importing all exported members
You can import everything that’s imported by a module like this:
```JavaScript
import * as Utils from 'app.js';
```
This allows you access to members with the dot notation:
```JavaScript
Utils.myLogger();
```

#### Importing a module with a default member
You import the default member by giving it a name of your choice. In the following example _**Logger**_ is the name given to the imported default member:
```JavaScript
import Logger from 'app.js';
```
And here’s how you would import non-default members on top of the default one:
```JavaScript
import Logger, { Alligator, myNumbers } from 'app.js';
```

<br />



## Example
```JavaScript
//------ lib.js ------
export let counter = 3;
export function incCounter() {
	counter++;
}
```
```JavaScript
//------ main1.js ------
import { counter, incCounter } from './lib';

// The imported value `counter` is live
console.log(counter); // 3
incCounter();
console.log(counter); // 4

// The imported value can’t be changed
counter++; // TypeError
```

<br />