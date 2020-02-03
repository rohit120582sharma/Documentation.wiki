Everything in Mongoose starts with a Schema. Each schema defines the **shape/structure** of documents in a MongoDB collection. A collection in MongoDB is like a table and a document is kind of similar to a row in a relational database.

Each key in the schema defines a property in documents which will be cast to its associated SchemaType. Keys may also be assigned nested objects containing further key/type definitions.

Supported types are: **String**, **Number**, **Date**, **Buffer** (for storing binary data), **Boolean** and **ObjectID**.

Mongoose assigns each of your schemas an **_id** field by default if one is not passed into the Schema constructor. The type assigned is an **ObjectId** to coincide with MongoDB's default behavior. **ObjectId** schema type is the common syntax for creating a primary key in Mongoose and MongoDB.

Mongoose will, by default, "minimize" schemas by removing empty objects. This behavior can be overridden by setting minimize option to false. It will then store empty objects.

<br />

## Defining a schema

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