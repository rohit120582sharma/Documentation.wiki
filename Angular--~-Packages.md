## Introduction

#### _typescript.js_
Adds optional types, classes, and modules to JavaScript.

#### _core-js_
Modular standard library for JavaScript. Includes poly-fills for ES6 (shim.js)

#### _rxjs_
The `Reactive Extensions` for JavaScript (RxJS) is a set of libraries for composing asynchronous and event-based programs using observable sequences and fluent query operators. Using RxJS, developers represent asynchronous data streams with `Observables`, query asynchronous data streams using our many operators, and parameterize the concurrency in the asynchronous data streams using `Schedulers`.

#### _zone.js_
A zone is an execution context that persists across async tasks. You can think of it as `thread-local storage` for JavaScript Vms. Angular uses it for change detection.



### Angular Packages

#### _@angular/core_
provides basic functionality needed decorators, zones, dependency injection(DI), i18, lang, animation, reflection, metadata, linking, facades

#### _@angular/common_
provides support for directives, pipes, location and facades (async, collections and errors)

#### _@angular/compiler_
ahead of time (aot), just in time (jit) compilers, expression parsing, template parsing etc.

#### _@angular/platform-browser_
browser functionality; rendering, DOM events manager, adapters, location, history, sanitizing, security, window, collections

#### _@angular/platform-browser-dynamic_
dynamic browser functionality; resource loader, platform providers, imports, exports, lang etc.

#### _@angular/forms_
support for template driven and reactive forms

#### _@angular/http_
provides methods to perform http requests using and Http object. When Http is called it returns an `Observable` that emits a single `Response` when a response is recieved.

#### _@angular/router_
support for routing (i.e. routes, router outlets and router links)