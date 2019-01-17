# Introduction
Mocking in Jest is about replacing dependencies with the Mock Function.

The Mock Function provides features to:
* Capture calls
* Set return values
* Change the implementation or promise resolution

There are three main types of module and function mocking in Jest:
* `jest.fn`: Mock a function
* `jest.mock`: Mock a module
* `jest.spyOn`: Spy or mock a function

<br />


## Mock a function with jest.fn
The most basic strategy for mocking is to reassign a function to the **Mock Function**. Then, anywhere the reassigned functions are used, the mock will be called instead of the original function:

One of the chances to use the Mock Function is that when your code supports dependency injection.

```JavaScript
import * as app from "./app";
import * as math from "./math";

math.add = jest.fn();
math.subtract = jest.fn();

test("calls math.add", () => {
    app.doAdd(1, 2);
    expect(math.add).toHaveBeenCalledWith(1, 2);
});
test("calls math.subtract", () => {
    app.doSubtract(1, 2);
    expect(math.subtract).toHaveBeenCalledWith(1, 2);
});
```

<br />


## Mock a module with jest.mock
A more common approach is to use `jest.mock` to automatically set all exports of a module to the Mock Function. The only disadvantage of this strategy is that it’s difficult to access the original implementation of the module.

```JavaScript
import * as app from "./app";
import * as math from "./math";

// Set all module functions to jest.fn
jest.mock("./math.js");

test("calls math.add", () => {
    app.doAdd(1, 2);
    expect(math.add).toHaveBeenCalledWith(1, 2);
});
test("calls math.subtract", () => {
    app.doSubtract(1, 2);
    expect(math.subtract).toHaveBeenCalledWith(1, 2);
});
```

<br />


## Spy or mock a function with jest.spyOn
Sometimes you only want to watch a method be called, but keep the original implementation:

```JavaScript
import * as app from "./app";
import * as math from "./math";

test("calls math.add", () => {
    const addMock = jest.spyOn(math, "add");

    // calls the original implementation
    expect(app.doAdd(1, 2)).toEqual(3);

    // and the spy stores the calls to add
    expect(addMock).toHaveBeenCalledWith(1, 2);
});
```

In other cases, you may want to mock a function (it's implementation), but then restore the original implementation later in the suite:

```JavaScript
import * as app from "./app";
import * as math from "./math";

test("calls math.add", () => {
    const addMock = jest.spyOn(math, "add");

    // override the implementation
    addMock.mockImplementation(() => "mock");
    expect(app.doAdd(1, 2)).toEqual("mock");

    // restore the original implementation
    addMock.mockRestore();
    expect(app.doAdd(1, 2)).toEqual(3);
});
```




