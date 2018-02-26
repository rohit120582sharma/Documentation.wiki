<pre>
+ Introduction
		+ `ngrx` is a collection of reactive libraries for angular, containing a redux implementation and many other useful libraries.
		+ `Redux` is a great pattern for centralizing state management with immutable data structures. This concept is called Single Source of Truth.
		+ `Redux` is all about simplyfying how we store and update application state. It also ensures a one-directional flow, by making the state read-only.
		+ There are 3 major components which help to build this system:
			+ Store
				+ The store is where all of application state lives.
			+ Action
				+ An `action` decribes what to change in the `store`. The 'action' is only mechanism the app has to communicate with the `store`.
			+ Reducer
				+ A `reducer` is a pure function that will accept a state and an action as parameters, and based on the action, will give you a new representation of the state. That means, it takes the state, makes a copy of it and then applies the changes to the copy.
				+ A `reducer` is kind of intermediary which determines what the final state will be for an `action`. While `actions` define what you would like to do, the exact specifics of what happens and how new `state` is defined is handled by `reducer`.
		+ The way we can see everything working is by calling the `dispatch` method on the store object and specifying an action. It enforces a chain of command to update the state of application as following. Fire an `action` which tells what to do. Then relies on `reducer` which in-turn updates the state stored in the `store`. Then `store` tends to fire back to application with updates.

		+ References
			+ https://malcoded.com/posts/angular-ngrx-guide
			+ https://www.youtube.com/watch?v=mhA7zZ23Odw&feature=youtu.be
			+ https://blog.angular-university.io/how-does-angular-2-change-detection-really-work/


	+ Principles
		+ The `state` of entire application is stored in a single location. You don't have to search across a variety of data stores to find the part of your state you want to update. Keeping everything stored in a single location also ensures you don't have to worry about keeping all of this data in-sync!
		+ The state should be read-only and can only be modified through `actions`. You should ensure random parts of application can't access the store and modify the state stored inside it. The only way app can modify is by relying on `actions`.
		+ You just specify what the final state should be. To keep things simple, your state is never modified or mutated. You use a `reducer` to just specify what the final result of your state should be. The `reducer` responsibility is to maintain the integrity of the data. So we can go forward or backward if we need to undo an action. There are 3 things can't be done with reducer
				+ Mutate it's arguments
				+ Perform side effects like API calls and routing transitions
				+ Call non-pure functions


	+ Setup
		+ Install a bunch of external packages
			```
			npm install @ngrx/core --save
			npm install @ngrx/store --save
			npm install @ngrx/effects --save
			```

		+ Actions: Events in Redux
			+ actions are events. They report that something happened. They do not describe, how the state has to be changed.
			+ Every action has a type. The type is typically a string, that describes what happened. For example `MouseDown`.
			+ Actions can also carry a (optional) payload. This payload can be any JavaScript object.

			counter.action.ts
			```JavaScript
			import { Action } from '@ngrx/store';

			export const INCREMENT = 'INCREMENT';
			export const DECREMENT = 'DECREMENT';
			export const RESET = 'RESET';

			export class ResetAction implements Action {
				public type = RESET;
				constructor(public payload?: number) {
				}
			}
			export class IncrementAction implements Action {
				public type = INCREMENT;
				constructor(public payload?: number) {
				}
			}
			export class DecrementAction implements Action {
				public type = DECREMENT;
				constructor(public payload?: number) {
				}
			}
			```

		+ Reducers: Events handler in Redux
			+ Now that we have events in form of actions, we need corresponding event listeners. These listeners are called reducers. These reducers are the only structure that is allowed to alter the state. All state changes are implemented inside of reducers.The combination of these reducers will make up your application state:

			counter.reducer.ts
			```JavaScript
			// counter.ts
			import { Action } from '@ngrx/store';
			import * as CounterAction from './counter.action';

			export function counterReducer(state: number = 0, action: Action) {
				switch (action.type) {
					case CounterAction.INCREMENT:
						return (state + Number(action.payload));

					case CounterAction.DECREMENT:
						return (state - Number(action.payload));

					case CounterAction.RESET:
						return 0;

					default:
						return state;
				}
			}
			```

		+ State: Single source of truth in Redux
			+ Next, we need to create one "Application State". This is, because our Redux store can only consist of one JavaScript object.

			app.state.ts
			```JavaScript
			import { counterReducer } from './counter.reducer';

			// Interface of our application state
			export interface AppState {
				counter: number;
			}

			// Map of all reducers, we want to register
			export const reducers = {
				counter: counterReducer
			};
			```

		+ Register: Congifure all reducers in the store
			+ In your app's main module, import reducers and use the `StoreModule.forRoot(reducers)` function to provide them to Angular's injector:

			app.module.ts
			```JavaScript
			import { NgModule } from '@angular/core'
			import { StoreModule } from '@ngrx/store';
			import { reducers } from './app.state';

			@NgModule({
			imports: [
				BrowserModule,
				StoreModule.forRoot(reducers)
			]
			})
			export class AppModule {}
			```

		+ Dispatching Actions
			+ You can then inject the `Store` service into your components and services.
			+ Use `store.select` to select slice(s) of state. Selectors are a concept of ngrx-store. They are just small and simple functions, that allow us, to get only the part of the application state, that we are interested in.
			+ The `async` pipe is a little helper angular provides. It allows us, to resolve observables directly form our template's HTML code. It takes care of all the technical difficulties, including unsubscribing from the observable.
			
			```JavaScript
			import { Store } from '@ngrx/store';
			import { AppState } from './app.state';
			import { IncrementAction, DecrementAction, ResetAction } from './counter';

			@Component({
				selector: 'my-app',
				template: `
					<button (click)="increment()">Increment</button>
					<div>Current Count: {{ counter | async }}</div>
					<button (click)="decrement()">Decrement</button>

					<button (click)="reset()">Reset Counter</button>
				`
			})
			class MyAppComponent {
				counter: Observable<number>;

				constructor(private store: Store<AppState>){
					this.counter = store.select('counter');
				}

				increment(){
					this.store.dispatch(new IncrementAction(1));
				}

				decrement(){
					this.store.dispatch(new DecrementAction(1));
				}

				reset(){
					this.store.dispatch(new ResetAction());
				}
			}
			```


	+ Dealing with Side-Effects
		+ side-effects are considered "evil" in the ngrx ecosystem. But sometimes, they can not be avoided.
		+ The most common example of an side effect is a http-request. We make it at some point, but we don't know when it comes back. It is an asynchronous operation. To deal with this kind of side-effects, the ngrx team has created a module called `ngrx/effects`.
</pre>