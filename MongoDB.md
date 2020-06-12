* MongoDB is an open-source document-oriented database. It stores data in flexible, **JSON-like** documents.
* MongoDB is a **NoSql** document store. We don’t have relationships between documents.
* In relational databases we have tables and rows, in MongoDB we have collections and documents. A document can contain sub-documents.
* MongoDB is a **schemaless** document store, but you should always use schemas if you don't want to go crazy.
* **MongoDB Atlas** is a cloud solution and **Compass** is a GUI tool to connect to database and look into it.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/mongodb_architecture.png" alt="MongoDB Architecture" />
</div>

***
<br />





## Setup MongoDB Server
1. First be sure you have the right MongoDB version from [MongoDB](https://www.mongodb.org/downloads) and [Node.js](http://nodejs.org/) installed. You can install MongoDB via Homebrew as well.

```bash
$ brew install mongodb
```

2. Create a database directory to store MongoDB data

```bash
## create a directory
$ sudo mkdir -p /data/db

## configure the path. If you get permission issue, then add Sudo before the command
$ mongod --dbpath "/data/db"

## set the right permission on this directory
$ sudo chown -R `id -un` /data/db
```

***
<br />





## Start MongoDB Server
1. Start the MongoDB server on a local server
```bash
$ mongod
```

2. You can use **Shell** to connect to running server
```bash
## start the Shell
$ mongo --port 27017

## Shell commands to use the database
> show dbs
> use <database>
> show collections
> db.<collection>.find()
```

***
<br />





## Connect to MongoDB
Use **MongoDB driver** for Node to connect to running MongoDB server from the node application

```bash
$ npm install mongodb --save
```
```javascript
const MongoClient = require('mongodb').MongoClient;

const url = 'mongodb://localhost:27017';
const dbName = 'myproject';
const client = new MongoClient(url);

client.connect(function(err) {
	console.log("Connected successfully to server");
	const db = client.db(dbName);
	client.close();
});
```

