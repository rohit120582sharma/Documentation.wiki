# HTTP Server
An HTTP server caters to client requests and sends the appropriate response.

Like some Node modules for example `npm`, `fs` etc., Node JS `http` module is also part of basic Node JS Platform. We don’t need to do anything to setup Node JS HTTP module.

We just need to import `http` module and start writing some code to develop HTTP server.

To handle or provide services to client requests, we use some Routings.

**Serialize**: translating an object into a format that can be stored or transferred. JSON, XML, CSV, and others are popular ways to serialize the data.

**Deserialize**: It is opposite; converting the format back into an object.

**Routing**: Mapping Http requests to content whether actual files that exist on the server or not.

```JavaScript
var http = require('http');
var fs = require('fs');
var port = 3000;

var server = http.createServer(function(request, response){
	/* ----------------------------
	Routing
	---------------------------- */
	if(request.url === '/'){
		fs.createFileStrem(`${__dirname}/index.html`).pipe(response);
	}else if(request.url === '/api'){
		var obj = {
			firstName: 'Rohit',
			lastName: 'Sharma'
		};
		response.writeHead(200, {'Content-Type':'application/json'});
		response.write(JSON.stringify(obj));
		response.end();
	}else{
		response.writeHead(400, {'Content-Type': 'text/plain'});
		response.write('No page available');
		response.end();
	}
});
server.listen(port, function(){
	console.log('Server running on port ' + port);
});
```


