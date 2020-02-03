Mongoose is an **"Object Document Mapper" (ODM)** library that is commonly used in a Node.js application with a MongoDB database.

Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

The core concepts are that we work with **schemas** and **models** where we define how our data should look like. This means that Mongoose allows you to define schemas with strongly typed data. Once a schema is defined, Mongoose lets you create a model based on a specific schema. A Mongoose Model is then mapped to a MongoDB Document via the Model's schema definition.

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

