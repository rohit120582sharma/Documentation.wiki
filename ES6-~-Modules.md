## Introduction
With ES2015 (ES6), we get built-in support for modules in JavaScript.

Like with CommonJS, each file is its own module.

To make objects, functions, classes or variables available to the outside world it’s as simple as exporting them and then importing them where needed in other files.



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

#### _Exporting with alias_
You can also give an aliases to exported members with the `as` keyword:
```JavaScript
export { myNumbers, myLogger as Logger, Alligator };
```

#### _Default export_
You can define a default export with the `default` keyword:
```JavaScript
export default function myLogger(){
	console.log(myNumbers, pets);
}
```



## Importing
Importing is also very straightforward, with the `import` keyword, members to be imported in curly brackets and then the location of the module relative to the current file:
```JavaScript
import { myLogger, Alligator } from 'app.js';
```

#### _Importing with alias_
You can also alias members at import time:
```JavaScript
import myLogger as Logger from 'app.js';
```

#### _Importing all exported members_
You can import everything that’s imported by a module like this:
```JavaScript
import * as Utils from 'app.js';
```
This allows you access to members with the dot notation:
```JavaScript
Utils.myLogger();
```

#### _Importing a module with a default member_
You import the default member by giving it a name of your choice. In the following example `Logger` is the name given to the imported default member:
```JavaScript
import Logger from 'app.js';
```
And here’s how you would import non-default members on top of the default one:
```JavaScript
import Logger, { Alligator, myNumbers } from 'app.js';
```

