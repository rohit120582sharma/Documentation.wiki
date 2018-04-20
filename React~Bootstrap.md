# Project and Workflow setup
## Introduction
**Create React App** is a new officially supported way to create single-page React applications. It offers a modern build setup with no configuration. `create-react-app` is a global command-line utility that you use to create new projects.

### References
* [https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md)



## Getting Started
### Installation
First, install the global package:
```Console
npm install -global create-react-app
```

### Creating an App
This will take a while as npm installs the transitive dependencies, but once it’s done, you will see a list of commands you can run in the created folder:
```Console
create-react-app hello-world
```

### Starting the Server
Run below commands to launch the development server. The browser will open automatically with the created app’s URL.
```Console
cd hello-world
npm start
```

### Building for Production
To build an optimized bundle, run `npm run build`. It is minified, correctly envified, and the assets include content hashes for caching.

### Change the configuration
If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (Webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.
***
<br />







# Adding Bootstrap
Install React Bootstrap and Bootstrap from npm. React Bootstrap does not include Bootstrap CSS so this needs to be installed as well:
```Console
npm install --save react-bootstrap bootstrap@3
```

Import Bootstrap CSS and optionally Bootstrap theme CSS in the beginning of your `src/index.js` file:
```JavaScript
import 'bootstrap/dist/css/bootstrap.css';
import 'bootstrap/dist/css/bootstrap-theme.css';
// Put any other imports below so that CSS from your
// components takes precedence over default styles.
```

Import required React Bootstrap components within `src/containers/App/App.js` file or your custom component files:
```
import { Navbar, Jumbotron, Button } from 'react-bootstrap';
```
***
<br />







# Folders & Files Structure
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/react_redux_file_architecture_1.png" />

***
<br />







# Rendering Components
