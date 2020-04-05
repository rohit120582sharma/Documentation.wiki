## Routers
### \<BrowserRouter>
It uses the HTML5 history API (pushState, replaceState and the popState event) to keep your UI in sync with the URL.

It creates an instance object of history for our entire App component that keeps track of the current location (**history.location**) and also the previous locations in a stack. When the current location changes, the view is re-rendered and you get a sense of navigation.

The history object has methods used to navigate through the history stack by going back or forward a page.

* **basename: string**
    * The base URL for all locations. If your app is served from a sub-directory on your server, you’ll want to set this to the sub-directory. A properly formatted basename should have a leading slash, but no trailing slash.

* **forceRefresh: bool**
    * If true the router will use full page refreshes on page navigation. You probably only want this in browsers that don’t support the HTML5 history API.

<br />



### \<HashRouter>
The \<HashRouter>, on the other hand, uses the hash portion of the URL (**window.location.hash**) to remember things.

Do use a \<HashRouter> if you are using a static file server.

***
<br />







## Route Matching
### Route Component
Its most basic responsibility is to render some UI when a location matches the route’s path.

* There are 3 ways to render something with a \<Route>. Each is useful in different circumstances. You should use only one of these props on a given \<Route>.
    * **component** - A React component to render only when the location matches. It will be rendered with `route props`. When you use component (instead of render or children, below) the router uses `React.createElement` to create a new `React element` from the given component. This results in the existing component unmounting and the new component mounting instead of just updating the existing component.
    * **render** - This expects a function that returns a JSX when the location matches the route’s path. This allows for convenient inline rendering and wrapping without the undesired remounting explained above.
    * **children** - It is similar to render. However, children gets rendered regardless of whether the path is matched with the location or not.

* **path: string**
    * Any valid URL path that path-to-regexp understands. Routes without a path always match.

* **exact: bool**
    * When true, will only match if the path matches the location.pathname exactly.

* **sensitive: bool**
    * When true, will match if the path is case sensitive.

* **strict: bool**
    * When true, a path that has a trailing slash will only match a location.pathname with a trailing slash. This has no effect when there are additional URL segments in the location.pathname.

```javascript
# Path		location.pathname	matches
# /one/		/one				no
# /one/		/one/				yes
# /one/		/one/two			yes
```

***
<br />







## Navigation
### \<Link>
Provides declarative, accessible navigation around your application.

* **to: string**
    * A string representation of the location to link to, created by concatenating the location’s pathname, search, and hash properties.

* **to: object**
    * An object that can have any of the following properties:
        * **pathname**: A string representing the path to link to.
        * **search**: A string representation of query parameters.
        * **hash**: A hash to put in the URL, e.g. **#a-hash**.

* **replace: bool**
    * When true, clicking the link will replace the current entry in the history stack instead of adding a new one.

<br />



### NavLink Component
A special version of the \<Link> that will add styling attributes to the rendered element when it matches the current URL.

* **activeClassName: string**
    * The class to give the element when it is active. The default given class is `active`. This will be joined with the className prop.

* **activeStyle: object**
    * The styles to apply to the element when it is active.

* **exact: bool**
    * When true, the active class/style will only be applied if the location is matched exactly.

* **isActive: func**
    * A function to add extra logic for determining whether the link is active. This should be used if you want to do more than verify that the link’s pathname matches the current URL’s pathname.

<br />



### Redirect Component
Rendering a \<Redirect> will navigate to a new location. The new location will override the current location in the history stack, like server-side redirects (HTTP 3xx) do.

* **to: string / to: object**
* **exact: bool**
* **strict: bool**

***
<br />







## Route Parameters
### history
* **push(path, [state])** - (function) Pushes a new entry onto the history stack
* **go(n)** - (function) Moves the pointer in the history stack by n entries
* **goBack()** - (function) Equivalent to go(-1)
* **goForward()** - (function) Equivalent to go(1)

<br />



### match
A match object contains information about how a <Route path> matched the URL. match objects contain the following properties:

* **params** - (object) Key/value pairs parsed from the URL corresponding to the dynamic segments of the path
* **isExact** - (boolean) true if the entire URL was matched (no trailing characters)
* **path** - (string) The path pattern used to match. Useful for building nested \<Route>s
* **url** - (string) The matched portion of the URL. Useful for building nested \<Link>s

<br />

