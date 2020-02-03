Mongoose is an **"Object Document Mapper" (ODM)** library that is commonly used in a Node.js application with a MongoDB database.

Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

The core concepts are that we work with **schemas** and **models** where we define how our data should look like. This means that Mongoose allows you to define schemas with strongly typed data. Once a schema is defined, Mongoose lets you create a model based on a specific schema. A Mongoose Model is then mapped to a MongoDB Document via the Model's schema definition.

***
<br />




## Getting Started
1. First start the MongoDB server on a local machine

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




## Defining a Schema
Everything in Mongoose starts with a Schema. Each schema defines the shape/structure of documents in a MongoDB collection. A collection in MongoDB is like a table and a document is kind of similar to a row in a relational database.

Each key in the schema defines a property in documents which will be cast to its associated SchemaType. Keys may also be assigned nested objects containing further key/type definitions.

Supported types are: **String**, **Number**, **Date**, **Buffer** (for storing binary data), **Boolean** and **ObjectID**.

Mongoose assigns each of your schemas an **_id** field by default if one is not passed into the Schema constructor. The type assigned is an **ObjectId** to coincide with MongoDB's default behavior. **ObjectId** schema type is the common syntax for creating a primary key in Mongoose and MongoDB.

Mongoose will, by default, "minimize" schemas by removing empty objects. This behavior can be overridden by setting minimize option to false. It will then store empty objects.

```javascript
const mongoose = require('mongoose');

// Author shcema
const authorSchema = new mongoose.Schema(
    {
        name: {
            firstName: {
                type: String,
                required: true
            },
            lastName: {
                type: String,
                required: true
            }
        },
        biography: {
            type: String
        },
        profilePicture: {
            type: Buffer
        },
        created: { 
            type: Date,
            default: Date.now
        },
        tags: [String]
    },
    {
        minimize: false,
        timestamp: true
    }
);

module.exports = authorSchema;
```




