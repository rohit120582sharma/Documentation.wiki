**Node.js (Node)** is an open source runtime environment.

C++ has many features that let it interact with the OS directly; JavaScript does not! So it has to work with C++ to control these computer features and this combination is known as **Node**.

It is a wrapper around **Google JavaScript V8 engine** which is completely written in C++ Language with built-in modules *`(fs, http, crypto, zip, ...)`* providing rich features through easy-to-use asynchronous APIs.

<br />

JavaScript role in Node:
* It saves data and functionality (code)
* It uses that data by running functionality (code) on it
* It has a ton of built-in labels that trigger Node features that are built in C++ to use our computer’s internals via **Libuv**.

Libuv is a bunch of pre-written C++ code, technically built separately from Node. It links up effectively between C++ code written in Node with any computer internal feature.

`JS » Node » Libuv » Computer feature (e.g. network, file system)`

<br />

Some other characteristics:
* It is not a framework or web-framework or language.
* It is the cross-platform environment and can run on OS X, Windows, Linux, and IBM etc.
* It provides an **event-driven** architecture and **non blocking I/O** that is optimised and scalable.
* It is not for **Multi-Threaded** applications. It follows **Single Thread with Event Loop** architecture.
* It uses **npm** as a package manager to handle dependencies.
* It uses **CommonJS** for its module loader. Using **require** we can get access to built in and 3rd party npm modules.

<br />

We can use Node Platform to develop the following kind of applications:
* Tooling (build, automation, etc)
* APIs (REST, GraphQL, Realtime, etc)
* Shareable libraries
* Desktop applications

### References
* [Node - Journal Dev](https://www.journaldev.com/node-js/)
***

<br />







# Node Platform Components
### Node CLI
Node.js Platform has a CLI (Command Line Interface) to run basic commands and also script files. When we install Node, by default we will get this component.

There are two modes to use the Node command:
* **REPL**:
    * Node comes with virtual environment called REPL (aka Node shell) which stands for **Read-Eval-Print-Loop**. REPL can be started by simply running following command on shell.
    * The common way of starting the Node.js REPL is invoking the `node` command with no arguments.
    * The Node.js REPL also loads all the standard libraries in the global context
    * There are some special commands that you can send to the REPL. These commands start with a dot:
        * The `.exit` command finishes the REPL session
        * The `.editor` command is quite useful to type multi-line content
        * The `.help` command gives a list with the available commands
    ```shell
    $ node
    ```
* **Execute Script**:
    * Execute a script by using a single file path argument.
    ```shell
    $ node filename.js
    ```

<br />



### NPM
NPM (Node Package Manager) is the package manager for the JavaScript platform. When you install *Node*, *npm* is automatically installed.

It is a command line interface program to manage `Node.js` libraries. It revolutionised the way JavaScript developers work.

It is all about code-sharing and re-usability. It enables JavaScript developers to do three main things:
* Share their code with other developers
* Re-use own code in other projects
* Use code written by others in their projects

NPM uses *Semantic Versioning (SemVer)* format for packages versioning.

<br />



### Package.json
It is a plain JSON(Java Script Object Notation) text file which contains all metadata information about Node project / application.

Every Node.js Package or Module should have this file at root directory to describe its metadata in plain JSON Object format.

NPM (Node Package Manager) uses this *package.json* file information about Node.js Application information or Node.js Package details.

This file contains two mandatory directives
* **name**: it is a unique Node.js Package (Module) name or our Node.js Project name. Without this directive, we cannot install our Node Package by using NPM.
* **version**: it is the Node.js Package version number. NPM uses this version number to install or uninstall or update the right package in our Node Environment.


