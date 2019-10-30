# Introduction
NodeJS is an open source runtime environment.

C++ has many features that let it interact with the OS directly; JavaScript does not! So it has to work with C++ to control these computer features and this combination is known as **NodeJS**.

It is a wrapper around **Google JavaScript V8 engine** which is completely written in C++ Language with built-in modules *`(fs, http, crypto, zip, ...)`* providing rich features through easy-to-use asynchronous APIs.

<br />

JavaScript role in NodeJS:
* It saves data and functionality (code)
* It uses that data by running functionality (code) on it
* It has a ton of built-in labels that trigger Node features that are built in C++ to use our computer’s internals via **Libuv**.

Libuv is a bunch of pre-written C++ code, technically built separately from Node. It links up effectively between C++ code written in Node with any computer internal feature.

`JS » Node » Computer feature (e.g. network, file system)`

<br />

Some other characteristics:
* It is not a framework or web-framework or language.
* It is the cross-platform environment and can run on OS X, Windows, Linux, and IBM etc.
* It provides an **event-driven** architecture and **non blocking I/O** that is optimised and scalable.
* It is not for **Multi-Threaded** applications. It follows **Single Thread with Event Loop** architecture.
* It uses *`npm`* as a package manager to handle dependencies.
* It uses *`CommonJs`* for its module loader. Using *`require`* we can get access to built in and 3rd party npm modules.

<br />

We can use NodeJS Platform to develop the following kind of applications:
* Tooling (build, automation, etc)
* APIs (REST, GraphQL, Realtime, etc)
* Shareable libraries
* Desktop applications

### References
* [NodeJS - Journal Dev](https://www.journaldev.com/node-js/)
***

<br />







# Node JS Platform Components
### Node CLI
Node JS Platform has a CLI (Command Line Interface) to run basic commands and also script files. When we install Node JS Platform, by default we will get this component.

There are two modes to use the Node command:
* REPL
    * Node.js comes with virtual environment called REPL (aka Node shell). REPL stands for *Read-Eval-Print-Loop*. It is a quick and easy way to test simple Node.js/JavaScript code.
   * REPL can be started by simply running node on shell/console without any arguments as follows.
        ```console
        $ node
        ```
* Execute Script
    * To start a REPL with no arguments, and to execute a script by using a single file path argument.
        ```console
        $ node filename.js
        ```

<br />



### NPM
NPM (Node Package Manager) is the package manager for the JavaScript platform. When you install *Node.js*, *npm* is automatically installed.

It is a command line interface program to manage `node.js` libraries. It revolutionised the way JavaScript developers work.

It is all about code-sharing and re-usability. It enables JavaScript developers to do three main things:
* Share their code with other developers
* Re-use own code in other projects
* Use code written by others in their projects

NPM uses *Semantic Versioning (SemVer)* format for packages versioning.

<br />



### package.json
It is a plain JSON(Java Script Object Notation) text file which contains all metadata information about Node JS Project or application.

Every Node JS Package or Module should have this file at root directory to describe its metadata in plain JSON Object format.

NPM (Node Package Manager) uses this *package.json* file information about Node JS Application information or Node JS Package details.

This file contains two mandatory directives
* **name**: it is a unique Node JS Package (Module) name or our Node JS Project name. Without this directive, we cannot install our Node JS Package by using NPM.
* **version**: it is the Node JS Package version number. NPM uses this version number to install or uninstall or update the right package in our NODE JS Environment.


