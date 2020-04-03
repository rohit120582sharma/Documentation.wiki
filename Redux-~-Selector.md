Selectors can compute derived data, allowing Redux to store the minimal possible state.

Selectors are efficient. A selector is not recomputed unless one of its arguments changes.

Selectors are composable. They can be used as input to other selectors.

_**Reselect**_ is a simple library for creating memoized, composable selector functions.

_**Reselect**_ provides a function _**createSelector**_ for creating memoized selectors.

The _**createSelector**_ takes an array of input-selectors and a transform function as its arguments. If the Redux state tree is changed in a way that causes the value of an input-selector to change, the selector will call its transform function with the values of the input-selectors as arguments and return the result. If the values of the input-selectors are the same as the previous call to the selector, it will return the previously computed value instead of calling the transform function.

### References
* [https://github.com/reduxjs/reselect](https://github.com/reduxjs/reselect)

***
<br />







## Install and Example

```Console
npm install reselect --save
```

In the example below, _**getVisibilityFilter**_ and _**getTodos**_ are input-selectors. They are created as ordinary non-memoized selector functions because they do not transform the data they select. _**getVisibleTodos**_ on the other hand is a memoized selector. It takes _**getVisibilityFilter**_ and _**getTodos**_ as input-selectors, and a transform function that calculates the filtered todos list.

```JavaScript
import { createSelector } from 'reselect';
​
const getVisibilityFilter = state => state.visibilityFilter;
const getTodos = state => state.todos;
​
export const getVisibleTodos = createSelector(
	[getVisibilityFilter, getTodos],
	(visibilityFilter, todos) => {
		switch (visibilityFilter) {
			case 'SHOW_ALL':
				return todos
			case 'SHOW_COMPLETED':
				return todos.filter(t => t.completed)
			case 'SHOW_ACTIVE':
				return todos.filter(t => !t.completed)
		}
	}
);
```

***
<br />







## Composing Selectors
The Composed Selectors are built through reselects _**createSelector**_ function. The first argument is an array of selector functions. These can either be base selectors or other composed selectors. _**createSelector**_ gets the values of those selectors and then passes them as variables into a callback that is provided as the second argument. The return value of this callback is going to be the return value of the selector.

Here is _**getVisibleTodos**_ being used as an input-selector to a selector that further filters the todos by keyword:

```JavaScript
const getKeyword = state => state.keyword;
​
const getVisibleTodosFilteredByKeyword = createSelector(
	[getVisibleTodos, getKeyword],
	(visibleTodos, keyword) => visibleTodos.filter(todo => todo.text.indexOf(keyword) > -1)
);
```

***
<br />







## Connecting a Selector to the Redux Store
If you are using **React Redux**, you can call selectors as regular functions inside _**mapStateToProps()**_:

```JavaScript
import { connect } from 'react-redux';
import { toggleTodo } from '../actions';
import TodoList from '../components/TodoList';
import { getVisibleTodos } from '../selectors';

const mapStateToProps = state => {
	return {
		todos: getVisibleTodos(state)
	}
}
const mapDispatchToProps = dispatch => {
	return {
		onTodoClick: id => {
			dispatch(toggleTodo(id))
		}
	}
}
const VisibleTodoList = connect(mapStateToProps, mapDispatchToProps)(TodoList);
export default VisibleTodoList;
```

***
<br />







## Accessing React Props in Selectors
Plz refer references

***
<br />







## Sharing Selectors with Props Across Multiple Component Instances
Plz refer references
