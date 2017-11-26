## Introduction
A module is a container or you can say it’s a logical grouping of components and other services.

In Angular, a module is a mechanism to group components, directives, pipes and services that are related, in such a way that can be combined with other modules to create an application.

Modules are a great way to organize an application and extend it with capabilities from external libraries. Many Angular libraries are modules (such as FormsModule, HttpModule, and RouterModule).

There are two types of modules, root modules and feature modules. If the module is importing the `BrowserModule` then it's a root module, if instead is importing the `CommonModule` then it is a feature module.

Every Angular app has at least one module class, the root module. You bootstrap that module to launch the application.



## Anatomy of an Angular Module
To create a module we need to use import `NgModule` from angular core.

An NgModule is a class adorned with the `@NgModule` decorator function. This helps us to define module directives.

`@NgModule` takes a metadata object that do the following:

* #### _declarations_
    * Declare which components, directives, and pipes belong to the module. For now we only have one component `CustomerComponent`.

* #### _imports_
    * Import other modules with the components, directives, and pipes needed by the components in this module.
    * For example, `BrowserModule` re-exports `CommonModule`, which makes available the built-in `NgIf` and `NgFor` directives. `FormsModule` provides directive functionality like `ngModel`, expressions and so on.
    * `RouterModule`, `BrowserModule`, `FormsModule`, `HttpModule` and `BrowserAnimationsModule` are examples of commonly imported modules.

* #### _exports_
    * If you want to export members of the module so that they can be used in component templates of other modules, these members would go in the exports array.
    * Make some of those classes public so that other component templates can use them.

* #### _bootstrap_
    * This section defines the first component which will run. For example we can have `HomeComponent`, `CustomerComponent` and so on. But the first component which will run is the `HomeComponent` so that we need to define in this section.

* #### _providers_
    * This is where injectables go. Things like `services`, `route guards` and `http interceptors` are example of injectables that should be part of the `providers` array.
    * Provide services at the application level that any application component can use.

* #### _entryComponents_
    * This is for components that can’t be found by the Angular compiler during compilation time because they are not referenced anywhere in component templates. It’s common for routed components not to be referenced at all in templates, but Angular takes care of adding those to `entryComponents` automatically, so there’s no need to add those yourself.
    * Components that should go into `entryComponents` are not that common. A good example would be `Angular Material dialogs`, because they are created dynamically, and the Angular compiler wouldn’t know about them otherwise.

```JavaScript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from "@angular/forms"
import { HomeComponent } from '../Component/HomeComponent';
import { CustomerComponent } from '../Component/CustomerComponent';

@NgModule({
	imports: [BrowserModule, FormsModule],
	providers: [],
	declarations: [HomeComponent, CustomerComponent],
	bootstrap: [HomeComponent]
})
export class MainModule{
}
```

