In this section of the tutorial we'll look at Unit and End-to-End testing...

### Setup Jest

#### Add Jest to eslintrc.js

So that eslint will not complain about Jest we need to add it to the environment property:

_.eslintrc.js_

```js
// ...

env: {
  browser: true,
  jest: true
},

```