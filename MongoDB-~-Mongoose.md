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




## Defining a schema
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

***
<br />




## Creating and saving models
Once we have schema, we need to compile that into a **Model**. A model is a class with which we construct documents.

The **mongoose.model()** method takes two arguments. The first argument is the singular name of the collection that this model is for. The second argument is the schema that defines the shape of documents in this collection.

Next we can create an instance object based on that class, and this object maps to a document in MongoDB database.

The created object has a method called **save()**. Here we're dealing with an asynchronous operation, because it's going to take some time to save this course to the database, because we are going to access the file system.

MongoDB assigns a unique identifier to the object when saved as document in the collection.

```javascript
const Author = mongoose.model('author', authorSchema);

// Create Author
const author = new Author({
    name: {
        firstName: 'Rohit',
        lastName: 'Sharma'
    },
    biography: 'My story',
    tags: ['vaporizing', 'talking']
});
author.save()
    .then(data => console.log(data))
    .catch(err => console.error(err));
```

***
<br />




## Association with nested schema
Create two schemas that will demonstrate how to create a relationship to another schema: "**author**" and "**book**". The book schema will contain a reference to the author by using the **ObjectId** schema type.

Referencing documents (normalization) is a good approach when you want to enforce data consistency. Because there will be a single instance of an object in the database.

```javascript
const mongoose = require('mongoose');

// Book Schema
var bookSchema = new mongoose.Schema(
    {
        title: {
            type: String,
            unique: true,
            required: true
        },
        summary: {
            type: String
        },
        thumbnail: {
            type: Buffer
        },
        tags: [ String ],
        isPublished: {
            type: Boolean,
            default: false
        },
        author: {
            type: mongoose.Schema.Types.ObjectId,
            required: true,
            ref: 'author'
        },
    },
    {
        timestamp: true
    }
);

module.exports = bookSchema;
```

***
<br />




## Querying Documents
#### Logical queries, Regular expression, Pagination, Counting etc.

```javascript
async function getAuthors(){
    const pageSize = 10;
    const pageNumber = 2;
    try {
        const author = await Author
            .find({ biography: /.*host.*/i })
            .where('name.firstName').equals('Rohit')
            .where('tags').in(['vaporizing', 'talking'])
            .skip((pageNumber - 1) * pageSize)
            .limit(pageSize)
            .sort('name.firstName')
            .select('name biography profilePicture');
        console.log(author);
    } catch(err) {
        console.error(err);
    }
}
```

#### Querying association with populates

Population is the process of automatically replacing the specified paths in the document with document(s) from other collection(s).

```javascript
async function getBookById() {
    const author = await Author.create({
        name: {
            firstName: 'Rohit',
            lastName: 'Sharma'
        }
    });
    const book = await Book.create({
        title: 'Hum log',
        author: author._id
    });
    const match = await Book.findById(book.id).populate('author');

    // Show book with author data
    console.log(match);
}
```




