### JavaScript Parser
Parsing is taking raw code and turning it into a more abstract representation of the code.

A parser takes input in the form of a sequence of tokens or program instructions and usually builds a data structure in the form of a parse tree or an abstract syntax tree.

A parser is commonly used as a component of an interpreter or a compiler. The overall process of parsing involves three stages:
* _**Lexical Analysis**_: A lexical analyzer is used to produce tokens from a stream of input string characters, which are broken into small components to form meaningful expressions.
* _**Syntactic Analysis**_: Checks whether the generated tokens form a meaningful expression. These work to form an expression and define the particular order in which tokens must be placed.
* _**Semantic Parsing**_: The final parsing stage in which the meaning and implications of the validated expression are determined and necessary actions are taken.

_**JavaScript Parser**_ gets the JavaScript code and constructs the data structure called _**ATS**_ (Abstract Syntax Tree) and _**Scope**_ based on it. Then the _**bytecode**_ generator walks those structure and generates the bytecode. It is then interpreted by the interpreter.

<div>
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/js_parser.png" />
</div>