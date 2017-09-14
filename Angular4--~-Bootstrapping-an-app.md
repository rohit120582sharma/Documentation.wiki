## Introduction
* It's JavaScript MVC framework to create and maintain Single Page Application (SAP).
* With client-side templating and heavy use of JavaScript; creating and maintaining large application can be very tedious. Angular removes this cruft.
* Angular uses TypeScript which is a superset of JavaScript.

### Reference
* [https://toddmotto.com/](https://toddmotto.com/)





------------------------------------------------------------------------------------------------
## Set up the Development Environment
You need to set up your development environment before you can do anything.

### Tools
* Node.js® and npm - Install Node.js® and npm if they are not already on your machine. Verify that you are running at least node 6.9.x and npm 3.x.x by running `node -v` and `npm -v` in a terminal/console window. Older versions produce errors, but newer versions are fine.
* [Webpack](https://github.com/rohit120582sharma/Documentation/wiki/Webpack) - Webpack has become the defacto standard when building Angular applications.
* [tsconfig.json](https://github.com/rohit120582sharma/Documentation/wiki/tsconfig.json) - It has become the defacto standard when building Angular applications.


### Create a new project and skeleton application by running the following commands:
#### Initialize package manager
Node.js creates `package.json` which is configuration listing the third party packages your project uses.
```
npm init
```

#### Install other dependencies
Angular applications and Angular itself depend upon features and functionality provided by a variety of third-party packages. These packages are maintained and installed with the Node Package Manager
```
npm install @angular/common@latest @angular/compiler@latest @angular/compiler-cli@latest @angular/core@latest @angular/forms@latest @angular/http@latest @angular/platform-browser@latest @angular/platform-browser-dynamic@latest @angular/platform-server@latest @angular/router@latest @angular/animations@latest --save

npm install core-js rxjs zone.js --save

npm install @angular/material --save
npm install @ng-bootstrap/ng-bootstrap --save
npm install bootstrap --save
npm install typescript --save-dev

npm install lite-server --save-dev
npm install concurrently --save-dev
```

#### Write npm script
```
"scripts": {
	"ng": "ng",
	"start": "ng serve",
	"dev": "concurrently \"lite-server\" \"webpack --watch\"",
	"build": "ng build",
	"test": "ng test",
	"lint": "ng lint",
	"e2e": "ng e2e"
}
```


### Serve the application
Go to the project directory and run `npm dev` to launch the sample application.





------------------------------------------------------------------------------------------------
## Bootstrap
Bootstrapping Angular applications automatically using the `app-root` element in the `index.html` is very easy and suitable for most cases.

### Root Component
To bootstrap an Angular app, we need a root component.
```
// app.component.ts
import { Component } from '@angular/core';

@Component({
	selector: 'app-root',
	template: require('./app.component.html'),
	styles: [require('./app.component.css').toString()]
})
export class AppComponent{
	title = 'app';
}
```

### Root module
Each root component lives within a module, and these are defined using @NgModule. Here’s the typical @NgModule for an Angular application, which will need to import our root component:
* declarations: Registers particular components within this module
* bootstrap: Tells the module which component to bootstrap
* imports: Imports other modules into this module
```
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component.ts';

@NgModule({
	declarations: [AppComponent],
	imports: [BrowserModule],
	providers: [],
	bootstrap: [AppComponent]
})
export class AppModule{
}
```

### Bootstrapping
Now we’ve got a root component and root module, we need to learn how to bootstrap that particular module.

As Angular can be bootstrapped in multiple environments, such as server-side, we need to import a module specific to the environment we’re bootstrapping in. For browser bootstrapping, we need to import something called the platform-browser-dynamic module.

Angular is built on the latest standards of the web platform. Targeting such a wide range of browsers is challenging because they do not support all features of modern browsers. You'll need polyfills to run an Angular application in most browsers.

The next step is telling what module you’d like to bootstrap.
```
import 'core-js';
import 'reflect-metadata';
import 'zone.js/dist/zone';

import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

import { AppModule } from './app/app.module.ts';

platformBrowserDynamic().bootstrapModule(AppModule);
```