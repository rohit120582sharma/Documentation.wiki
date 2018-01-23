# Introduction
Express JS is a Light-weight Web Framework to develop Web Applications very easily and quickly in Node JS Platform.

Express JS is philosophically similar to jQuery. Making web applications with the vanilla Node.js APIs can be verbose, confusing, and limited in features. Developers often have to write a lot of boilerplate code. Express exists to cut down on this boilerplate code by simplifying the APIs of Node.js and adding helpful new features.

HTTP Module is a basic module to develop HTTP based Networking applications. Node JS: Connect Module is developed on top of HTTP module to provide some extract features like Cookies, Middleware, CSRF etc. Node JS: Express module is developed on top of Connect module to provide some more additional features on top of HTTP and Connect Modules.

<div align='center'>
<br>
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/request_flow_in_express.png">
</div>

Express app roughly consists of these parts:
* **Dependencies**: A set of statements to import dependencies
* **Instantiations**: A set of statements to create objects
* **Configurations**: A set of statements to configure system and custom settings
* **Middleware**: A set of statements that is executed for every incoming request
* **Routes**: A set of statements that defines server routes, endpoints, and pages
* **Bootup**: A set of statements that starts the server and makes it listen on a specific port for incoming requests

### References
* [Pro-Express JS - Book]()
* [Express in Action - Book]()
***








# Configurations
The most common and versatile way is to use `app.set` to define a value and use `app.get` to retrieve the value based on the key/name of the setting.

System settings are env, views, view engine, view cache, trust proxy, x-powered-by, etag etc.

**Environments**: Most applications don’t run in a single environment. Those environments usually include at least development, testing and production. Each of the environments puts a different requirement on the app and the code needs to accommodate different environments without developers, having to modify it every time we deploy to a different environment.

```JavaScript
var express = require('express');
path = require('path');

var app = express();

app.set('port', process.env.PORT || 3000);
app.set('view cache', true);
app.set('views', path.resolve(__dirname, 'views'));
app.set('view engine', 'ejs');
app.set('trust proxy', false);
app.set('case sensitive routing', false);
app.set('strict routing', false);
app.set('x-powered-by', false);
app.set('subdomain offset', 3);

if(process.env.NODE_ENV === 'development'){
	// Connect to development database
}else if(process.env.NODE_ENV === 'production'){
	// Connect to production database
}

var server = app.listen(app.get('port'), ()=>{
	console.log('Express server listening on port ' + server.address().port);
});
```
***








# Middleware
In Request-Response model, web servers listen for requests, parse those requests, and send responses. The Node runtime will get these requests first and turn them from raw bytes into two JavaScript objects that you can handle: one object for the `request (req)` and one object for the `response (res)`.

These two objects will be sent to a JavaScript function that you’ll write. You’ll parse `req` to see what the user wants and manipulate `res` to prepare your response.

In Node, these two objects are passed through just one function. But in Express, these objects are passed through an array of functions, called the `middleware stack`. So rather than one monolithic request handler function, you call several request handler functions in a sequence that each deal with a small chunk of the work. These smaller request handler functions are called `middleware` functions, or `middleware`.

Middleware can handle tasks from logging requests to sending static files to setting HTTP headers.

When finished with one middleware, calls `next()` to defer to the next middleware in the chain.

Eventually, one of these functions in the stack must call `res.end`, which will end the request.

When your app is in error mode, all regular middleware is ignored and Express will execute only error-handling middleware functions. To enter error mode, simply call next with an argument `next(new Error('Something bad happened!'))`.

To set up middleware, we use the `app.use()` method. The method `app.use()` has one optional string parameter path and one mandatory function parameter callback.

<div align='center'>
<br>
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/middleware_chain_in_express.png">
</div>

```JavaScript
var express = require('express');
var morgan = require('morgan');
var favicon = require('serve-favicon');

var expressApp = express();

/* Logger middleware : logs all incoming requests */
expressApp.use(morgan('short'));

/* favicon middleware : serve favicon */
app.use(favicon(path.join(__dirname, 'public/favicon.ico')));

/* Static files server middleware : serve static files */
expressApp.use('/assets', express.static(path.join(__dirname, 'public/assets')));

/* root middleware : serve static files */
expressApp.use('/', (request, response, next)=>{
	response.writeHead(200, {'Content-Type':'text/plain'});
	response.end(`Hello, world!`);
});

/* 404 handler middleware */
expressApp.use(function(request, response) {
	response.status(404);
	response.send('File not found!');
});

/* error handler middleware */
expressApp.use((err, request, response, next)=>{
	response.status(500);
	response.send('Internal server error.');
});

expressApp.listen(3000);
```
***








# Routing
Routing is mapping different requests to different request handlers. In other word, it is a way to map requests to specific handlers depending on their URL and HTTP verb.

Routers are basically middleware. Like middleware, it breaks the one monolithic request handler function into smaller pieces. Unlike middleware, these request handlers are executed conditionally, depending on what URL and HTTP method a client sends.

Routing can map to a simple string for URL. It can also match against patterns or regular expressions.


### The features of routing
Grabbing parameters to routes: grab a parameter is by putting it in your route with a colon in front of it. To grab the value, you’ll look inside the `params` property of the request.

Grabbing query arguments: use query strings to dynamically pass information in URLs.


### Routers
A router is an isolated instance of middleware and routes. Routers can be thought of as `mini` applications only capable of performing middleware and routing. Every express application has a built-in app router.

Routers can be used to split your application into many smaller applications that you can later put together.

The main difference is that it can’t stand alone; it has to be plugged into a grown-up app. Routers can do the same routing that big apps can do and they can use middleware.

<div align='center'>
<br>
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/router_in_express.png">
</div>

```JavaScript
// app.js
var path = require("path");
var express = require("express");
var zipdb = require("zippity-do-dah");
var ForecastIo = require("forecastio");

var expressApp = express();
var weather = new ForecastIo("YOUR FORECAST.IO API KEY HERE");

expressApp.set('views', path.resolve(__dirname, 'views'));
app.set('view engine', 'ejs');

expressApp.get('/', (request, response)=>{
	response.render('index');
});
expressApp.get((/^\/(\d{5})$/, (request, response, next)=>{
	var zipcode = req.params[0];
	var location = zipdb.zipcode(zipcode);
	if (!location.zipcode) {
		next();
		return;
	}
	var latitude = location.latitude;
	var longitude = location.longitude;
	weather.forecast(latitude, longitude, function(err, data) {
		if (err) {
			next();
			return;
		}
		res.json({
			zipcode: zipcode,
			temperature: data.currently.temperature
		});
	});
});
expressApp.use((request, response)=>{
	response.status(404);
	response.render('404');
});
```
```HTML
<!-- 404 -->
<% include header %>
	<h1>404 error! File not found.</h1>
<% include footer %>

<!-- index -->
<% include header %>
	<h1>What’s your ZIP code?</h1>
	<form class="pure-form">
		<fieldset>
			<input type="number" name="zip" placeholder="zip-code" autofocus required>
			<input type="submit" class="pure-button pure-button-primary" value="Go">
		</fieldset>
	</form>
	<script src="//ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
	<script src="/main.js"></script>
<% include footer %>
```
***








# REST APIs
At a high level, APIs are ways for one piece of code to talk to another piece of code.

REST APIs stands for `Representational State Transfer` APIs and it is resource based where computers(client-server code) communicate over a network and usually over the internet using `HTTP` or over another protocol like `FTP`.

An API in the context of Express is a web service that accepts requests and returns structured data (JSON in many cases). The fundamentals of an Express API are pretty straightforward: take a request, parse it, and respond with a JSON object and an HTTP status code. You’ll use middleware and route to take requests and parse them, and you’ll use Express’s conveniences to respond to requests.

There’s a common application pattern: create, read, update, and delete. It’s shortened to CRUD.

HTTP methods or HTTP verbs tell a server to take appropriate action on the resources.

HTTP methods and how they relate to common application actions.
* **`GET`** typically corresponds to reading resources.
* **`POST`** typically corresponds to creating resources
* **`PUT/PATCH`** typically corresponds to changing resources
* **`DELETE`** typically corresponds to removing resources

Versioning your API is helpful for compatibility. Express’s router feature helps you create different versions of your API.

There are lots of HTTP status codes (code 404 is perhaps the most famous). A good API uses these status codes properly. Express adds a method called `status` to the HTTP response object.
***








# Views
Views allow you to dynamically render HTML. This both allows you to change the HTML on the fly and to write the HTML in other languages.

Express has a view system that can dynamically render HTML pages. You call `response.render` to dynamically render a view with some variables. Before doing this, you must configure Express to use the right view engine in the right folder.

Many templating engines have been ported to work with Express. A popular one is called EJS, which is the simplest for folks who know already HTML.

```JavaScript
expressApp.get('/', (request, response)=>{
	response.render('index', {
		message: 'Hey everyone! This is my webpage.'
	});
});
```

```HTML
<!-- index.ejs -->
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<title>Hello, world!</title>
	</head>
	<body>
		<%= message %>
	</body>
</html>
```


