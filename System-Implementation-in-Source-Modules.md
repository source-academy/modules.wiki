This page contains information regarding how the module system has been implemented in Source.

# Transpilation
Both bundles and tabs are transpiled from Typescript into a type of Immediately Invoked Function Expression or (IIFE). Read more about IIFEs [here](https://en.wikipedia.org/wiki/Immediately_invoked_function_expression).

Using `rollup`, files for each tab and bundle are bundled together into a single file.

For example, the two files:
```ts
// example/functions..ts
export function func_a() {
  return 0;
}

// example/index.ts
export {
  func_a,
} from './functions.ts';
```
will be transpiled into a single file:
```js
// bundles/example.js
(function() {
  'use strict';
  var exports = {};
  exports.func_a = function() {
    return 0;
  }
})
```
As an example, the bundle of the `pix_n_flix` module can be seen [here](https://github.com/source-academy/modules/blob/gh-pages/bundles/pix_n_flix.js).

`js-slang` loads and evaluates the transpiled code at runtime.

Currently, the code is transpiled to target ES5 Javascript.

An IIFE, also known as a Self-Executing Anonymous Function, is a way to execute functions immediately, as soon as they are created. They are very useful because they do not pollute the global object, and they are a simple way to isolate variable declarations. A simple example of an IIFE is shown below.
```
(function () {
  const foo = "bar";
  return foo;
})();
```
In this example, the IIFE consists of a constant declaration where the string `"bar"` is assigned to the symbol `foo`. Thereafter, the value assigned to the symbol `foo` within the function body is returned from the IIFE. This IIFE can be consumed in the following way.
```
const result = (function () {
  const foo = "bar";
  return foo;
})();
```
By doing this, the result of evaluating the IIFE will be assigned to the symbol `result` which can be used by the program that is consuming the IIFE. In this contrived example, `result` will evaluate to the string `"bar"`. 

The Source Modules system takes advantage of the benefits that come with the use of IIFEs. In the system, Source Modules bundles and tabs are transpiled into an IIFE which are thereafter served in the static server. The Source Module IIFE files are then downloaded by the instances of Source Academy on the student's browsers, evaluated into a JavaScript object, and thereafter cached by the Source implementation library. 

This is somewhat similar to the CommonJS modules of NodeJS where JavaScript programs are wrapped in a function that takes in `exports`, `module`, `require`, `__filename` and `__dirname` as parameters as documented [here](https://nodejs.org/docs/latest/api/modules.html). 



