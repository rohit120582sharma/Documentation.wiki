## Route Parameters
When a **\<Route>** matches, it passes the **location**, **match**, and **history** objects to the rendered component as props.

```javascript
componentDidMount(){
  console.log(this.props.match);
  console.log(this.props.history);
  console.log(this.props.location);
}
```


#### Extract Route Params
We can use the **useParams** hook here to access the dynamic pieces of the URL in functional component.

```javascript
function Child() {
  let { id } = useParams();

  return (
    <div>
      <h3>ID: {id}</h3>
    </div>
  );
}
```


#### withRouter
It is a higher-order component. You can get access to the **history** object’s properties and the closest **\<Route>'s match** via the **withRouter** higher-order component. It will pass updated **match**, **location**, and **history** props to the wrapped component whenever it renders.

```javascript
/* -----------------------
MyComponent.js
----------------------- */
import { withRouter } from 'react-router-dom';
export default withRouter(MyComponent);
```

***
<br />







## Route Change Events
```javascript
import React, { Component } from 'react';
import { withRouter } from 'react-router-dom';

class App extends Component {
  constructor(props) {
    super(props);
    
    // Here we go
    this.props.history.listen((location, action) => {
      console.log("on route change");
    });
  }

  render() {
    return (
      <h1>App Component...</h1>
    );
  }
}
export default withRouter(App);
```

***
<br />







## Gaurds
Protected routes (routes that only certain users can access based on their authentication status or some set of criteria) are an important part of any web application.

```javascript
/* -----------------------
PrivateRoute.js
----------------------- */
import React from 'react';
import { Route, Redirect } from 'react-router-dom';

const PrivateRoute = ({ component: Component, ...rest }) => (
  <Route
    {...rest}
    render={(props) => (
      fakeAuth.isAuthenticated === true
        ? <Component {...props} />
        : <Redirect to={{
            pathname: '/login',
            state: { from: props.location }
          }} />
    )}
  />
);

export default PrivateRoute;
```

```javascript
/* -----------------------
App.js
----------------------- */
import React from 'react';
import { Switch, Route } from 'react-router-dom';

import Public from './Public';
import Protected from './Protected';
import PrivateRoute from './PrivateRoute';

class App extends React.Component {
  render(){
    return (
      <Switch>
        <Route path="/public" component={Public} />
        <PrivateRoute path="/protected" component={Protected} />
      </Switch>
    );
  }
}
```

<br />
