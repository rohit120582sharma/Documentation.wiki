### Package Management
* __Problem__: Need to organize your project and your dependencies
* __Solution__: `NPM`
* __Reason__: NPM is pretty much the de-facto package manager

### JavaScript flavor
* __Problem__: ECMAScript 5 sucks
* __Solution__: `ES6 & TypeScript`
* __Reason__: Interesting new features: arrow functions, module import/export capabilities, de-structuring, template strings, let and const, generators, promises.

### Transpiling
* __Problem__: Many browsers that are still massively in use don’t implement ES6. You need a program that translates/transpiles your modern ES6 into equivalent, well-supported ES5.
* __Solution__: `Babel`
* __Reason__: Works perfectly and it’s pretty much the de-facto standard. Transpiles server-side.
* __Notes__: You will use babel-loader, a Webpack loader

### Linting
* __Problem__: There’s a zillion ways of writing JavaScript and consistency is hard to achieve. Coding standards need to be maintained and some bugs can be prevented with a linter.
* __Solution__: `ESLint`
* __Reason__: Great code insight and very configurable.

### Bundling
* __Problem__: You are no longer using a flat file or sequence of files. Dependencies need to be resolved and loaded properly.
* __Solution__: `Webpack`
* __Reason__: Highly configurable. Can load all sorts of dependencies and assets. It’s pluggable. It’s pretty much the de-facto bundler for React projects.
* __Notes__: You should also learn about babel-loader, style-loader, css-loader, file-loader, url-loader.

### UI framework / state management
* __Problem__: This is one of the big ones. SPAs have grown more and more complex. Mutable state is particularly troublesome.
* __Solution__: `Angular and Redux`
* __Reason__: Instead of separating by technology "HTML/CSS/JavaScript" you break things up by their functionality "cohesive components". Your UI is a pure function of your state.

### Unit testing
* __Problem__: 
* __Solution__: `Karma & Jasmine`

### Styling
* __Problem__: Now that you have proper modules, you want them to be self-contained, reusable pieces of software that you can move around. Component styles should be as portable as the components themselves.
* __Solution__: CSS modules