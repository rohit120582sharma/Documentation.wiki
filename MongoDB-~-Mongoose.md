Mongoose is an **"Object Data Modeling" (ODM)** library for MongoDB and Node.js.

Mongoose provides a straight-forward, **schema-based** solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

The core concepts are that we work with **schemas** and **models** where we define how our data should look like.

A Mongoose model is a wrapper on the Mongoose schema. A Mongoose schema defines the structure of the document with type casting, default values, validators, etc., whereas a Mongoose model provides an interface to the database for creating, querying, updating, deleting records, etc.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/mongodb_mongoose_architect.jpg" alt="Mongoose Architecture" />
</div>

***
<br />




## Getting Started
1. First start the [MongoDB server](https://github.com/rohit120582sharma/Documentation/wiki/MongoDB#start-mongodb-server) on a local machine

2. Next install Mongoose library

```bash
$ npm install mongoose --save
```

3. Next include **mongoose** in the project and open a connection to the database

```javascript
const mongoose = require('mongoose');

const PROTOCOL = 'mongodb';
const HOST = 'localhost';
const PORT = 27017;
const DB_NAME = 'blog';
const URL = `${PROTOCOL}://${HOST}:${PORT}/${DB_NAME}`;

mongoose.connect(URL, {useNewUrlParser: true})
    .then(() => {
        console.log('Connected to MongoDB...');
        // now start the web server
    })
    .catch((e) => {
        console.error('FATAL ERROR: could not connect to MongoDB server...');
        console.error(e);
    });
```

***
<br />

