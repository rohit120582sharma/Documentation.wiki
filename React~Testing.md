# Introduction
Jest is a JavaScript testing framework which is a super version of Jasmine.

Jest is a framework for testing component based applications specially like React application.

It comes ready with expectation syntax, mocks, and a powerful runner.

Istanbul (built-in to Jest) for coverage to enhance tests. It measures that how much of application's code the tests are covering/watching.

Place your tests in a `__tests__` folder, or name your test files with a `.spec.js` or `.test.js` extension. Whatever you prefer, Jest will find and run your tests.

### References
* [https://facebook.github.io/jest/docs/en/api.html](https://facebook.github.io/jest/docs/en/api.html)
* [https://facebook.github.io/jest/docs/en/expect.html](https://facebook.github.io/jest/docs/en/expect.html)
***
<br />







# Getting started
We're going to be using a few different libraries, we'll need to install them before we can use them.


### jest/jest-cli
Jest is the official testing framework released by Facebook and is a fantastic testing framework for testing React applications. It is incredibly fast, provides sandboxed testing environments, support for snapshot testing, and more. It comes by default with `create-react-app`.


### enzyme
Enzyme, a JavaScript testing library is a bit easier to work with and provides really nice methods for traversing/manipulating `React's virtual DOM output`.

Rather than testing the complete component tree with Enzyme, we can test just the output of the component. Any of the `component's` children will not be rendered. This is called `shallow rendering`.


### redux-mock-store
The redux-mock-store library allows us to easily make a redux store for testing. We will use it to test our action creators, middleware, and our reducers.

```Console
npm install --save enzyme
npm install --save enzyme-adapter-react-16
npm install --save sinon
npm install --save redux-mock-store
```
***
<br />







# Jest
## Suits
Jest provides a few methods we'll use quite a bit. Both of the following methods accept two arguments, the first being a description string and the second a function to execute:
* **describe()** : It provides a way for us to group our tests together in logical bundles.
* **it()** : It is where we will set our expectations.


## Expectations
Jest provides a few global commands in our tests by default. One of those is the expect() command. The expect() command has a few expectations which we can call on it:
* toBeTruthy()
* toBeFalsy()
* toBeCalled()
* etc.
***
<br />







# Enzyme
## shallow() / mount()
The `shallow()` rendering function only renders the component we're testing specifically and it won't render child elements. Instead we'll have to `mount()` the component as the child Header won't be available in the jsdom otherwise.


## find()
Pass it a selector and it will return a `ShallowWrapper` instance that wraps the found nodes. This function can take a string, function, or an object.


## simulate()
Use this method to simulate a click on the element
***
<br />







# Coverage Reporting
Run `npm test -- --coverage` (note extra `--` in the middle) to include a coverage report

`open coverage/lcov-report/index.html`
