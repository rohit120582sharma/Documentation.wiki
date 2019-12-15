In Request-Response model, web servers listen for requests, parse those requests, and send responses. The Node runtime will get these requests first and turn them from raw bytes into two JavaScript objects that you can handle: one object for the `request (req)` and one object for the `response (res)`.

These two objects will be sent to a JavaScript function that you’ll write. You’ll parse `req` to see what the user wants and manipulate `res` to prepare your response.

In Node, these two objects are passed through just one function. But in Express, these objects are passed through an array of functions, called the **middleware stack**. So rather than one monolithic request handler function, you call several request handler functions in a sequence that each deal with a small chunk of the work. These smaller request handler functions are called **middleware functions**, or **middleware**.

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

var app = express();

/* Logger middleware : logs all incoming requests */
app.use(morgan('short'));

/* favicon middleware : serve favicon */
app.use(favicon(path.join(__dirname, 'public/favicon.ico')));

/* Static files server middleware : serve static files */
app.use('/assets', express.static(path.join(__dirname, 'public/assets')));

/* root middleware : serve static files */
app.use('/', (req, res, next)=>{
	res.status(200);
	res.setHeader('Content-Type', 'text/plain');
	res.end(`Hello, world!`);
});

/* 404 handler middleware */
app.use(function(req, res) {
	res.status(404).send('File not found!');
});

/* error handler middleware */
app.use((err, req, res, next)=>{
	res.status(500).send('Internal server error.');
});

app.listen(3000);
```

