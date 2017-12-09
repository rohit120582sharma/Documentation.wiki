## Introduction
Angular provides `Unit testing`, `Integration testing` and `E2E (End-to-End) testing` all of which are very different from each other.

Unit testing works by isolating small "units" of code so that it can be tested from every angle while E2E testing works by testing full areas of the application by running a test through its entire stack of operations against a special HTTP server from the start to the end (hence end to end).

### Karma
Karma is a tool which lets us spawn browsers that are specified within its configuration file and run jasmine tests inside of them all from the command line. The results of the tests are also displayed on the command line.

A browser can be captured either:
* manually, by visiting the URL where the Karma server is listening (typically [http://localhost:9876/](http://localhost:9876/))
* or automatically by letting Karma know which browsers to start when Karma is run

Karma also watches all the development files for changes, specified within the configuration file, and whenever any file changes, it re-runs the tests automatically. Each browser then loads the source files inside an IFrame, executes the tests and reports the results back to the server.

Karma is not a testing framework, nor an assertion library. Karma just launches an HTTP server, handles the process of creating HTML files, opening browsers and running tests and returning the results of those tests to the command line.

### Jasmine
Jasmine is a testing framework that supports Behavior Driven Development. We write tests in Test Suites which are composed of one or more Test Specs which themselves are composed of one or more Test Expectations.

Main concepts:
* **Suites** - describe(string, function) functions, take a title and a function containing one or more specs.
* **Specs** - it(string, function) functions, take a title and a function containing one or more expectations.
* **Expectations** - are assertions that evaluate to true or false. Basic syntax reads expect(actual).toBe(expected)
* **Matchers** - are predefined helpers for common assertions. Eg: toBe(expected), toEqual(expected).

### References
[Jasmine Matchers](https://jasmine.github.io/edge/introduction.html#section-Included_Matchers)





## Set up a testing environment
The recommended approach is to install Karma (and all the plugins your project needs) locally in the project directory.

You will need to install `karma-cli` globally if you want to run Karma on Windows from the command line. Then you can run Karma simply by `karma` from anywhere and it will always run the local version.

### Packages
```Console
# Install Karma Commandline Interface:
npm install karma-cli -g

# Install Karma:
npm install karma --save-dev

# Install plugins that your project needs:
npm install karma-jasmine --save-dev
npm install karma-jasmine-html-reporter --save-dev
npm install karma-typescript --save-dev
npm install karma-typescript-angular2-transform --save-dev
npm install karma-chrome-launcher --save-dev
npm install karma-html-reporter --save-dev
npm install karma-coverage --save-dev

# Install Jasmine:
npm install jasmine-core --save-dev

# Install Jasmine type-definition:
npm install @types/jasmine --save-dev
```

### Configuration
In order to serve you well, Karma needs to know about your project in order to test it and this is done via a configuration file. The easiest way to generate an initial configuration file is by using the below command which will ask some configuration questions and will generate `karma.conf.js`.
```Console
karma init
```

Within the configuration file, the configuration code is put together by setting module.exports to point to a function which accepts one argument: the configuration object.
```JavaScript
// Karma configuration

module.exports = function(config) {
  config.set({

    // base path that will be used to resolve all patterns (eg. files, exclude)
    basePath: '',


    // frameworks to use
    // available frameworks: https://npmjs.org/browse/keyword/karma-adapter
    frameworks: ['jasmine', 'karma-typescript'],


    // list of files / patterns to load in the browser
    files: [
        // Polyfills
        'node_modules/core-js/client/shim.js',
        'node_modules/reflect-metadata/Reflect.js',

        // zone.js
        'node_modules/zone.js/dist/zone.js',
        'node_modules/zone.js/dist/long-stack-trace-zone.js',
        'node_modules/zone.js/dist/proxy.js',
        'node_modules/zone.js/dist/sync-test.js',
        'node_modules/zone.js/dist/jasmine-patch.js',
        'node_modules/zone.js/dist/async-test.js',
        'node_modules/zone.js/dist/fake-async-test.js',

        // RxJs
        { pattern: 'node_modules/rxjs/**/*.js', included: false, watched: false },
        { pattern: 'node_modules/rxjs/**/*.js.map', included: false, watched: false },

        // Assets
        { pattern: 'src/app/**/*.+(ts|html)' }
    ],


    // list of files to exclude
    exclude: [
        'node_modules'
    ],


    // preprocess matching files before serving them to the browser
    // available preprocessors: https://npmjs.org/browse/keyword/karma-preprocessor
    preprocessors: {
        '**/*.ts': ['karma-typescript', 'coverage']
    },

    karmaTypescriptConfig: {
        bundlerOptions: {
            entrypoints: /\.spec\.ts$/,
            transforms: [
                require('karma-typescript-angular2-transform')
            ]
        },
        compilerOptions: {
            lib: ['ES2015', 'DOM']
        }
    },

    // optionally, configure the reporter
    coverageReporter: {
        type : 'html',
        dir : 'coverage/'
    },


    // test results reporter to use
    // possible values: 'dots', 'progress'
    // coverage reporter generates the coverage
    // available reporters: https://npmjs.org/browse/keyword/karma-reporter
    reporters: ['progress', 'karma-typescript', 'kjhtml', 'coverage'],


    // web server port
    port: 9876,


    // enable / disable colors in the output (reporters and logs)
    colors: true,


    // level of logging
    // possible values: config.LOG_DISABLE || config.LOG_ERROR || config.LOG_WARN || config.LOG_INFO || config.LOG_DEBUG
    logLevel: config.LOG_INFO,


    // enable / disable watching file and executing tests whenever any file changes
    autoWatch: true,


    // start these browsers
    // available browser launchers: https://npmjs.org/browse/keyword/karma-launcher
    browsers: ['Chrome'],


    // Continuous Integration mode
    // if true, Karma captures browsers, runs the tests and exits
    singleRun: false,

    // Concurrency level
    // how many browser should be started simultaneous
    concurrency: Infinity
  })
}
```

### Run
To run the test, we need to start Karma test runner. By default, Karma will look for `karma.conf.js` file.
```Console
karma start
```
```Console
karma start --code-coverage
```





## Unit Testing
This is sometimes also called Isolated testing. It’s the practice of testing small isolated pieces of code. If your test uses some external resource, like the network or a database, it’s not a unit test.

### Setup and teardown
Sometimes in order to test a feature, we need to perform some setup.

These activities are called setup and teardown (for cleaning up) and Jasmine has a few functions we can use to make this easier:
* **beforeAll** - This function is called once, before all the specs in `describe` test suite are run.
* **afterAll** - This function is called once after all the specs in a test suite are finished.
* **beforeEach** - This function is called before each test specification, `it` function, has been run.
* **afterEach** - This function is called after each test specification has been run.

### Testing with Mocks & Spies
Testing with real instances of dependencies causes our test code to know about the inner workings of other classes resulting in tight coupling and brittle code.

The goal is to test pieces of code in isolation without needing to know about the inner workings of their dependencies.

We do this by creating Mocks; we can create Mocks using fake classes, extending existing classes or by using real instances of classes but taking control of them with Spys.

### Angular Test Bed
The Angular Test Bed (ATB) is a higher level Angular Only testing framework that allows us to easily test behaviours that depend on the Angular Framework.
* It allows us to test the interaction of a directive or component with it’s template.
* It allows us to easily test change detection.
* It allows us to test and use Angulars DI framework.
* It allows us to test user interaction via clicks & input fields.
* By using the ATB and fixtures we can inspect the components view through `fixture.debugElement` and also trigger a change detection run by calling `fixture.detectChanges()`.
