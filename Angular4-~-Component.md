## Introduction
In Angular, We create new custom tags with their own look and behaviour. An Angular application is therefore just a set of custom tags that interact with each other, we call these tags `Components`.

Components are the fundamental building block of Angular applications. Every component has an associated template, stylesheet, and a class with logic. 

Components are composable, we can build larger Components from smaller ones.

An Angular application is therefore architected as a tree of Components stemming from one root Component. When each Component renders, it recursively renders its children Components.

When we bootstrap an Angular application we are telling the browser to render that top-level root Component which renders it’s child Components and so on.

![Component](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/component-1.png)

### Architecting with Components
Architecting an Angular application means understanding that it’s just a tree of Components, each Component has some inputs and outputs and should have a clear responsibility with respect to the rest of the application.


### Reference
* [https://codecraft.tv/courses/angular/components](https://codecraft.tv/courses/angular/components/overview/)





------------------------------------------------------------------------------------------------
## Configuration
The way you make a class a component is by importing the `Component` member from the `@angular/core` library and decorating it using `@Component`.

Within the component decoration, you have a variety of configuration properties that help define this given component.
* **selector** - This is the name of the tag that the component is applied to.
* **templateUrl & styleUrls** - These define the HTML template and stylesheets associated with this component. You can also use `template` and `styles` properties to define inline HTML and CSS.
* **encapsulation** - This property is used to apply shadow DOM feature on component DOM.

Within the component's class, the various properties and methods are defined. Any properties and methods defined here are accessible from the template. And likewise, events that occur in the template are accessible within the component. It's also where dependency injection occurs within a constructor, which gives you access to various services.

```JavaScript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'app works!';
}
```

#### _Decorators_
* A Decorator is a special kind of declaration that can be attached to a class declaration, method, accessor, property, or parameter. Decorators use the form `@expression`, where expression must evaluate to a function that will be called at runtime with information about the decorated declaration.
* Decorator is used to attaching metadata
* Decorators provide a way to add both annotations and a meta-programming syntax for class declarations and members
* Decorators are an experimental feature that may change in future releases. To enable experimental support for decorators, you must enable the `experimentalDecorators` compiler option in your `tsconfig.json`.

#### _Metadata_
* Metadata describes how to process the class
* Metadata tells how a particular component is created and what are the functionality and features of a particular component
* Metadata defines how a particular component should behave





------------------------------------------------------------------------------------------------
## View Encapsulation
Angular is inspired from Web Components, a core feature of which is the shadow DOM.

The shadow DOM lets us include styles into Web Components without letting them leak outside the component’s scope.

Angular also provides this feature for Components and we can control it with the encapsulation property.

The valid values for this config property are:
* **`ViewEncapsulation.Native`** - Any styles we set on a component do not leak outside of the scope of the components with ViewEncapsulation.Native. However with ViewEncapsulation.Native our component is isolated from the global styles we’ve defined for our application.

* **`ViewEncapsulation.Emulated`** - Any styles we set on a component do not leak outside of the scope of the components but with ViewEncapsulation.Emulated our component still inherits global styles from twitter bootstrap.

* **`ViewEncapsulation.None`** - We are not encapsulating anything, the style we defined in our card form component has leaked out and started affecting the other components.

The default value is `ViewEncapsulation.Emulated`. Angular adds a unique attribute to the generated components HTML element and then targets the CSS specifically to that attribute for `ViewEncapsulation.Native` and `ViewEncapsulation.Emulated`.





------------------------------------------------------------------------------------------------
## Content projection
Sometimes the nature of a component means that the consumer would like to customise the view, the presentation of data, in a unique way for each use case.

Rather than trying to predict all the different configuration properties to support all the use cases we can instead use content projection. Giving the consumer the power to configure the presentation of the component as they want.

If we add the tag `<ng-content></ng-content>` anywhere in our template HTML for our component. The inner contents of the tags that define our component are then projected into this space.





------------------------------------------------------------------------------------------------
## Lifecycle Hooks
A component in Angular has a life-cycle, a number of different phases it goes through from birth to death.

We can hook into those different phases to get some pretty fine-grained control of our application.

To do this we add some specific methods to our component class which get called during each of these life-cycle phases, we call those methods hooks.

Each of these lifecycle hooks has an associated typescript interface of the same name. So `ngOnChanges` has an interface called `OnChanges`.

The hooks are executed in this order:
* **`constructor`** - This is invoked when Angular creates a component or directive by calling new on the class.

* **`ngOnChanges`** - Invoked every time there is a change in one of the input properties of the component.

* **`ngOnInit`** - Invoked when given component has been initialized. This hook is only called once after the first `ngOnChanges`.

* **`ngDoCheck`** - Invoked when the change detector of the given component is invoked. It allows us to implement our own change detection algorithm for the given component. `ngDoCheck` and `ngOnChanges` should not be implemented together on the same component.

* **`ngAfterContentInit`** - Invoked after Angular performs any content projection into the components view.

* **`ngAfterContentChecked`** - Invoked each time the content of the given component has been checked by the change detection mechanism of Angular.

* **`ngAfterViewInit`** - Invoked when binding of component's template is complete. The parent component is initialized first and if it has children, this callback is called after all children are ready.

* **`ngAfterViewChecked`** - Invoked when change-detection mechanism checks whether there are any changes in the component template's bindings. This callback may be called more than once as a result of modifications in this or other components.

* **`ngOnDestroy`** - This method will be invoked just before Angular destroys the component which means a component is removed from DOM (i.e. structural directives or router navigation). Use this hook to unsubscribe observables and detach event handlers to avoid memory leaks.





------------------------------------------------------------------------------------------------
## Data Binding
Data binding plays an important role in communication between a template and its component.

### Templating
### Property Binding
### Event Binding

Types
* Property Binding / Interpolation -> {{value}}
* Attribute Binding -> [Property] = "value"
* Event Binding -> (event)="event handler"
* Template Binding
* 2 way Data Binding -> [(ngModel)]="value"





------------------------------------------------------------------------------------------------
## Inter-component communication
#### _@Input_
Annotation used to define attributes that will receive values from the outside world. You bind producers of these values to the corresponding inputs of the component.

#### _@Output, EventEmitter_
Annotation used to define attributes that will be used to communicate with the outside world by emitting events. Receivers listen or subscribe to the events.




