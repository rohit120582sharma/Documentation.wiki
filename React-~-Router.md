An Single-page application (SPA) might have multiple views (aka pages), and unlike the conventional multi-page apps, navigating through these views shouldn’t result in the entire page being reloaded.

A router allows your application to navigate between different components, changing the browser URL, modifying the browser history, and keeping the UI state in sync.

React is a popular library for building SPAs. However, as React focuses only on building user interfaces, it doesn’t have a built-in solution for routing.

**React Router** is the most popular routing library for React. It’s a third-party library that’s widely popular for its design and simplicity.

It comprises three packages: **react-router**, **react-router-dom**, and **react-router-native**.

**react-router** is the core package for the router, whereas the other two are environment specific. You should use **react-router-dom** if you’re building a website, and **react-router-native** if you’re on a mobile app development environment using React Native.

```bash
$ npm install --save react-router-dom
```

### References
* [https://reacttraining.com/react-router/web/guides/basic-components](https://reacttraining.com/react-router/web/guides/basic-components)
* [https://www.sitepoint.com/react-router-v4-complete-guide/](https://www.sitepoint.com/react-router-v4-complete-guide/)
* [https://github.com/ReactTraining/react-router/tree/master/packages/react-router-redux](https://github.com/ReactTraining/react-router/tree/master/packages/react-router-redux)

***
<br />







# Primary Components
There are three primary categories of components in React Router:
* routers, like **\<BrowserRouter>** and **\<HashRouter>**
* route matchers, like **\<Route>** and **\<Switch>**
* and navigation, like **\<Link>**, **\<NavLink>**, and **\<Redirect>**

<br />



### Routers
**react-router-dom** provides **\<BrowserRouter>** and **\<HashRouter>** routers. The main difference between the two is the way they store the URL and communicate with your web server.

#### \<BrowserRouter>
* A **\<BrowserRouter>** uses regular URL paths. These are generally the best-looking URLs, but they require your server to be configured correctly. Specifically, your web server needs to serve the same page at all URLs that are managed client-side by React Router.
* The **\<BrowserRouter>** uses the HTML5 History API to keep track of your router history. Do use it if you have a server that responds to requests.

#### \< HashRouter >
* A **\<HashRouter>** stores the current location in the hash portion of the URL, so the URL looks something like `http://example.com/#/your/page`. Since the hash is never sent to the server, this means that no special server configuration is needed.

To use a router, just make sure it is rendered at the root of your element hierarchy. Typically you’ll wrap your top-level **\<App>** element in a router, like this:

```javascript
/* -----------------------
index.js
----------------------- */
import { BrowserRouter } from 'react-router-dom';

ReactDOM.render((
  <BrowserRouter basename="/">
    <App/>
  </BrowserRouter>
), document.getElementById('root'));
```

<br />



### Route Matching
There are two route matching components: **\<Route>** and **\<Switch>**

#### \<Route>
* The **\<Route>** component is the most important component in React router. It renders some UI if the current location matches the route’s path. Ideally, a **\<Route>** component should have a prop named path, and if the pathname is matched with the current location, it gets rendered.
* The path is used to identify the portion of the URL that the router should match. It uses the Path-to-RegExp library to turn a path string into a regular expression. It will then be matched against the current location.
* The **\<Route>** has three props that you can you use to define what gets rendered: **\<Route component>**, **\<Route render>**, **\<Route children>**


#### \<Switch>
* When multiple **\<Route>** are used together, all the routes that match are rendered inclusively.
* The **\<Switch>** component is used to group **\<Route>** together. With **\<Switch>**, only the first child **\<Route>** that matches the location gets rendered.


#### Route Params
* Params are placeholders in the URL that begin with a colon, like the **:id** param defined in the route in this example. A similar convention is used for matching dynamic segments in other popular web frameworks like Rails and Express.

```javascript
/* -----------------------
App.js
----------------------- */
import { Route, Switch } from 'react-router-dom';

<Switch>
  <Route exact path="/" exact={true} component={Home}/>
  <Route path="/category" component={Category}/>
  <Route path="/products" component={Products}/>
  <Route path="/products/:id" component={ProductDetail}/>

  {/* when none of the above match, <NoMatch> will be rendered */}
  <Route component={NoMatch}/>
</Switch>
```

<br />



### Navigation
There are three navigation components: **\<Link>**, **\<NavLink>**, and **\<Redirect>**

#### \<Link>
* A **\<Link>** component creates a link in the application. Wherever you render a **\<Link>**, an anchor (**\<a>**) will be rendered in your application’s HTML. However, using anchor links would result in a browser refresh, which we don’t want. So instead, we can use **\<Link>** to navigate to a particular URL and have the view re-rendered without a browser refresh.

#### \<NavLink>
* The **\<NavLink>** is a special type of **\<Link>** that can style itself as “active” when its to prop matches the current location.

#### \<Redirect>
* Any time that you want to force navigation, you can render a **\<Redirect>**. When a **\<Redirect>** renders, it will navigate using its prop.

```javascript
/* -----------------------
Header.js
----------------------- */
import { Link, NavLink } from 'react-router-dom';

<Link to='/'>Home</Link>
<NavLink
  to={{
    pathname: '/react',
    hash: '#submit',
    search: '?querySubmit=true'
  }}
  activeClassName='hurray'
>
  React
</NavLink>
```

```javascript
/* -----------------------
Child.js
----------------------- */
import { Redirect } from 'react-router-dom';

<Redirect from='/' to='/login' />
```


#### Programmatically
The **history** is a JavaScript library that lets you easily manage session history anywhere JavaScript runs. This object is provided by **this.props.history** object in React components. It provides a minimal API that lets you manage the history stack, navigate, confirm navigation, and persist state between sessions.

```javascript
navigateHandler = ()=>{
  this.props.history.push('/home');
}
```

***
<br />
