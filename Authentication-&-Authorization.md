Both the terms are often used in conjunction with each other in terms of security, especially when it comes to gaining access to the system.

Authentication means confirming your own identity, while authorization means granting access to the system. In simple terms, authentication is the process of verifying who you are, while authorization is the process of verifying what you have access to.

<br />


### Authentication
Authentication is about validating your credentials like User Name/User ID and password to verify your identity. The system determines whether you are what you say you are using your credentials.

Authentication is usually done by a username and password, and sometimes in conjunction with factors of authentication, which refers to the various ways to be authenticated.

Authentication factors determine the various elements the system use to verify one’s identity prior to granting him access to anything from accessing a file to requesting a bank transaction.

Based on the security level, authentication factor can vary from one of the following:
* **Single-Factor Authentication** - It’s the simplest authentication method which commonly relies on a simple password against a username to grant user access to a particular system such as a website or a network.
* **Two-Factor Authentication** - As the name suggests, it’s a two-step verification process which not only requires a username and password, but also something only the user knows, to ensure an additional level of security, such as an ATM pin.

<br />


### Authorization
Once your identity is verified by the system after successful authentication, you are then authorized to access the resources of the system.

It is the process to determine whether the authenticated user has access to the particular resources. It verifies your rights to grant you access to resources such as information, databases, files, etc. Authorization usually comes after authentication which confirms your privileges to perform. In simple terms, it’s like giving someone official permission to do something or anything.

***
<br />





# Building
## Setup
#### APIs
* √ User registration
* √ User login
* Password reset
* Email verification


#### Install the following dependencies:
* express - web framework
* mongoose - create models and schema
* config - Uued to retrieve jwtPrivateKey
* joi - validation function
* bcrypt - hashing the password to store in the database
* jsonwebtoken - generate and verify JWT

    ```Console
    npm i config joi express mongoose jsonwebtoken bcrypt
    ```


#### Config environment variable
* Set environment variable in Mac:

    ```Console
    export project_jwtPrivateKey=12345
    ```

* In the `config/custom-environment-variables.json`, add the following:

    ```JSON
    {
	    "jwtPrivateKey": "project_jwtPrivateKey"
    }
    ```

<br />






## Creating User Model
We have defined a schema here that just has a name, email, password. We have also added a method to the schema to generate auth token (JWT). We have also exported `validateUser` that will be used to check if all required fields are present before registering the user.

```JavaScript
const config = require("config");
const mongoose = require('mongoose');
const Joi = require('joi');
const jwt = require('jsonwebtoken');

// simple schema
const UserSchema = new mongoose.Schema({
	name: {
		type: String,
		required: true,
		minlength: 3,
		maxlength: 50
	},
	email: {
		type: String,
		required: true,
		minlength: 5,
		maxlength: 255,
		unique: true
	},
	password: {
		type: String,
		required: true,
		minlength: 3,
		maxlength: 1024
	},
	isActive: {
		type: Boolean,
		required: true
	},
	// give different access rights if admin or not 
	isAdmin: Boolean
});

// custom method to generate authToken 
UserSchema.methods.generateAuthToken = function() {
	//get the private key from the config file -> environment variable
	const token = jwt.sign({ _id: this._id, isAdmin: this.isAdmin }, config.get('jwtPrivateKey'));
	return token;
}

const User = mongoose.model('User', UserSchema);

// function to validate user 
function validateUser(user) {
	const schema = {
		name: Joi.string().min(3).max(50).required(),
		email: Joi.string().min(5).max(255).required().email(),
		password: Joi.string().min(3).max(255).required()
	};
	return Joi.validate(user, schema);
}

exports.User = User; 
exports.validateUser = validateUser;
```

<br />






## Authentication Middleware
This is our custom middleware that will be used to check if there is an existing and valid JWT present in the request headers. This is how we will be identifying the user.

```JavaScript
const config = require("config");
const jwt = require("jsonwebtoken");

module.exports = function(req, res, next) {
	//get the token from the header if present
	const token = req.headers["x-access-token"] || req.headers["authorization"];
	//if no token found, return response (without going to the next middelware)
	if (!token) return res.status(401).send("Access denied. No token provided.");

	try {
		//if can verify the token, set req.user and pass to next middleware
		const decoded = jwt.verify(token, config.get("jwtPrivateKey"));
		req.user = decoded;
		next();
	} catch (ex) {
		//if invalid token
		res.status(401).send("Invalid token.");
	}
};
```

<br />






## Handling User Routes
Here we have defined 2 routes, one is to get the current user using the `auth` middelware we have created earlier. Seconds one is to register to user. We will use `bcrypt` to hash the password.

```JavaScript
const express = require("express");
const bcrypt = require("bcrypt");
const Joi = require('joi');

const router = express.Router();
const auth = require("../middleware/auth");
const { User, validateUser } = require("../models/user.model");

router.get("/me", auth, async (req, res) => {
	const user = await User.findById(req.user._id).select("-password");
	res.send(user);
});
router.post("/", async (req, res) => {
	// validate the request body first
	const { error } = validateUser(req.body);
	if (error) return res.status(400).send(error.details[0].message);

	//find an existing user
	let user = await User.findOne({ email: req.body.email });
	if (user) return res.status(400).send("User already registered.");

	user = new User({
		name: req.body.name,
		password: req.body.password,
		email: req.body.email,
		isActive: true
	});
	user.password = await bcrypt.hash(user.password, 10);
	await user.save();

	// Send response
	res.send({
		name: user.name,
		email: user.email
	});
});
router.post("/login", async (req, res) => {
	// validate the request body first
	const { error } = validateLoginUser(req.body);
	if (error) return res.status(400).send(error.details[0].message);

	//find an existing user
	let user = await User.findOne({ email: req.body.email, isActive: true });
	if (!user) return res.status(400).send("Invalid email or password.");

	// Validate password
	const validPassword = await bcrypt.compare(req.body.password, user.password);
	if (!validPassword) return res.status(400).send("Invalid email or password.");

	// Create token and send with response
	const token = user.generateAuthToken();
	res.header("x-access-token", token);
	res.send({
		_id: user._id,
		name: user.name,
		email: user.email
	});
});

// validation login user
const validateLoginUser = (user) => {
	const schema = {
		name: Joi.string().min(3).max(50).required(),
		password: Joi.string().min(3).max(255).required(),
	};
	return Joi.validate(schema, user);
}

module.exports = router;
```

<br />






## Entrance to the app — Index.js
```JavaScript
const config = require("config");
const express = require("express");
const mongoose = require("mongoose");

const app = express();
const usersRoute = require("./routes/user.route");

//use config module to get the privatekey, if no private key set, end the application
if (!config.get("jwtPrivateKey")) {
	console.error("FATAL ERROR: jwtPrivateKey is not defined.");
	process.exit(1);
}

//connect to mongodb
mongoose
	.connect("mongodb://localhost/nodejsauth", { useNewUrlParser: true })
	.then(() => console.log("Connected to MongoDB..."))
	.catch(err => console.error("Could not connect to MongoDB..."));

// Middlewares
app.use(express.json());
//use users route for api/users
app.use("/api/users", usersRoute);

// Start and listen the server
const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`Listening on port ${port}...`));
```

<br />





