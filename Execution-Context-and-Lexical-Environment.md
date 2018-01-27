# Syntax Parsers
An intermediate program that reads your code and determines what it does and if its grammar is valid. It is part of a process where compiler/interpreter converts the code into a set of instructions which computer can understand.

It ignores all whitespace from the code when parsing.





# Lexical Environment
A lexical environment exists in programming languages in which where you write something or where something sits physically in the code is important.

The lexical scope of a function is statically defined by the function’s physical placement within the written source code.

A `LexicalEnvironment` is used to resolve identifiers.

The Lexical Environment object consists of three parts:
* Environment-Record: an object that has all local variables (like function arguments, variables, and functions etc.) as its properties. It is also called `variable environmen`t.
* **`this`** property which refers to an object.
* A reference to the outer lexical environment. The environment’s outer environment is the function’s scope. The outer lexical environment reference will be `null` only at the topmost level.





# Variable Environment
A `VariableEnvironment` is just the part of a `LexicalEnvironment` within the execution context. It is used to declare all variables, functions, and arguments defined inside that function.





# Execution Context aka Scope
Whenever any code is run (always by invoking a function) in JavaScript, it is run inside an execution context. In other words, whenever a function is invoked, a new execution context is created.

Every execution context has its own `Lexical Environment` and `Variable Environment`.

When an execution context is created, its `Lexical Environment` and `Variable Environment` components initially have the same value.

An execution context is created in two phases:
* **Creation phase**:
    * JavaScript engine sets up a specific environment before executing the code line by line.
    * All function arguments and variables are declared with equal to `undefined` value.
    * All functions are declared with the whole definition.
    * Process of declaring variables and functions before executing the code line by line is called **`Variable Hoisting`**.
    * A reference to an outer lexical environment is created. In other words, the scope chain is created which is used to resolve variables.
    * Setting of the value of context (**`this`**)
* **Execution phase**
    * JavaScript engine executes/runs the code line by line.
    * Values are assigned to function arguments and variables in the specific environment.

Active execution contexts logically form a stack. The top execution context on this logical stack is the running execution context. A new execution context is created whenever control is transferred from the executable code associated with the currently running execution context to executable code that is not associated with that execution context. The newly created execution context is pushed onto the stack and becomes the running execution context.

Execution context, execution environment, variable environment, and lexical environment ultimately are defining **`Scope`**.

<div align="center">
<br>
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/execution_context.png">
<br>
</div>




# Function Invocation and the Execution Stack
Every time a function is invoked, a new execution context is created for that function and put on top of the `Execution stack`.

The variables within it are set up during the creation phase and then code is executed line by line during the execution phase.

When the function finishes, it is removed from the top of the stack and control will return to the execution context below.

The browser always executes the current execution context that is atop the execution stack.

When JavaScript interpreter starts to execute/run a program, it first creates a `Global Execution Context` to execute the code not written inside a function. It is also called `Base Execution Context` which is created before any ECMAScript code is executed.





# Scope Chain
Scope means, where can I access a variable and chain is links of outer environment references. The outer reference is the execution context in which the function was created.

The scope chain of an execution context is the internal `chain` of Lexical Environments that is traversed during identifier resolution.

Nested scopes are handled by chaining environments: each environment points to its outer environment (whose scope surrounds its scope). In order to enable lexical scoping, functions remember the scope (=environment) they were defined in.

The scope chain is created when the function is invoked after creating the execution context of that function. It is it is read-only and exposed as `[[Scope]]` by browser.