In the source code for Video.js we use ES6 -- new syntax features of the JavaScript language. When building the final video.js file these features get converted (_transpiled_) to JavaScript that is compatible with older browsers. If you're contributing to video.js, here's a guide of the features we use.

- [Modules](#modules) (import/export)
- [`let` and `const`](#let-and-const)
- [Destructuring](#destructuring)

### Modules

> Language-level support for modules for component definition. Codifies patterns from popular JavaScript module loaders (AMD, CommonJS). Runtime behaviour defined by a host-defined default loader. Implicitly async model – no code executes until requested modules are available and processed. ([via babeljs.io](http://babeljs.io/docs/learn-es6/#modules))

### `let` and `const`

> Block-scoped binding constructs. let is the new var. const is single-assignment. Static restrictions prevent use before assignment ([babeljs.io](http://babeljs.io/docs/learn-es6/#let-const))

### Destructuring