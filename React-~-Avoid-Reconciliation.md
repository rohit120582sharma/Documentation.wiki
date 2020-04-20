React builds and maintains an internal representation of the rendered UI. It includes the React elements you return from your components. This representation lets React avoid creating DOM nodes and accessing existing ones beyond necessity, as that can be slower than operations on JavaScript objects. Sometimes it is referred to as a **“virtual DOM”**.

When a component’s props or state change, React decides to update DOM. React first renders your component, then compares the result with the previous render result. If the render results are different, React updates the DOM.

Even though React only updates the changed DOM nodes, re-rendering still takes some time.

***
<br />







## shouldComponentUpdate
You can speed all of this up by overriding the lifecycle function **shouldComponentUpdate**, which is triggered before the re-rendering process starts. The default implementation of this function returns **true**, leaving React to perform the update.

If you know that in some situations your component doesn’t need to update, you can return **false** from **shouldComponentUpdate** instead, to skip the whole rendering process, including calling **render()** on this component and below.

In most cases, instead of writing shouldComponentUpdate() by hand, you can inherit from **React.PureComponent**. It is equivalent to implementing shouldComponentUpdate() with a shallow comparison of current and previous props and state.

```javascript
shouldComponentUpdate(nextProps, nextState) {
  return true;
}
```

***
<br />







## React.memo()
**React.memo()** is a great tool to memoize functional components.

When a component is wrapped in **React.memo()**, React renders the component and memoizes the result. Before the next render, if the new props are the same, React reuses the memoized result skipping the next rendering.

The best case of wrapping a component in **React.memo()** is when you expect the functional component to render often and usually with the same props.

If the component doesn’t “re-render often with the same props”, most likely you don’t need **React.memo()**.

```javascript
export function Movie({ title, releaseDate }) {
  return (
    <div>
      <div>Movie title: {title}</div>
      <div>Release date: {releaseDate}</div>
    </div>
  );
}

export const MemoizedMovie = React.memo(Movie);
```



