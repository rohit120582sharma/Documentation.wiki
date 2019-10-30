Servers are the behind-the-scenes of all web application - where the client-side code/data comes from.

It is a computer connected to the internet - a permanent store of code/data, always on, ready to receive messages over the internet from users requesting code/data and send it back.

Sending the right data back requires using multiple features of the computer:
* **Network socket** - receive and send back messages over the internet
* **Filesystem** - that’s where the html/css/javascript code is stored in files
* **CPU** - for cryptography and optimizing hashing passwords
* **Kernel** - I/O management

Techniques:
* **Serialize**: translating an object into a format that can be stored or transferred. JSON, XML, CSV, and others are popular ways to serialize the data.
* **Deserialize**: It is opposite; converting the format back into an object.
* **Routing**: mapping http requests to content whether actual files that exist on the server or not.

<br />

```javascript
const http = require('http');
const port = 3000;

function onInBoundHandler(request, response) {
    /**
     * request » incomingData
     * response » outgoingData
     */
    if (request.url === '/api') {
        var obj = { firstName: 'Rohit', lastName: 'Sharma' };
        response.writeHead(200, {'Content-Type':'application/json'});
        response.write(JSON.stringify(obj));
        response.end();
    }
    response.end('Hello world!');
}
function onOutBoundHandler(request, response) {
    response.end('Sorry for the error!');
}

const server = http.createServer();
server.on('request', onInBoundHandler);
server.on('clientError', onOutBoundHandler);
server.listen(port, function() {
    console.log(`Server running on port ${port}`);
});
```



