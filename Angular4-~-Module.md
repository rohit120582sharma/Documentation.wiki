## Introduction
A module is a container or you can say it’s a logical grouping of components and other services.

Modules are a great way to organize an application and extend it with capabilities from external libraries. Many Angular libraries are modules (such as FormsModule, HttpModule, and RouterModule).

Every Angular app has at least one module class, the root module. You bootstrap that module to launch the application.



## NgModule
To create a module we need to use import `NgModule` from angular core.

An NgModule is a class adorned with the `@NgModule` decorator function. This helps us to define module directives.

`@NgModule` takes a metadata object that do the following:

#### _Declarations_
* Declare which components, directives, and pipes belong to the module. For now we only have one component `CustomerComponent`.

#### _Exports_
* Make some of those classes public so that other component templates can use them.

#### _Imports_
* Import other modules with the components, directives, and pipes needed by the components in this module.
* `BrowserModule` has components by which we can write IF conditions and FOR loop. `FormsModule` provides directive functionality like `ngModel`, expressions and so on.

#### _Bootstrap_
* This section defines the first component which will run. For example we can have `HomeComponent`, `CustomerComponent` and so on. But the first component which will run is the `HomeComponent` so that we need to define in this section.

#### _Providers_
* Provide services at the application level that any application component can use.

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

