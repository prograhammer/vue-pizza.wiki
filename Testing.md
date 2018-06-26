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

<a href="https://github.com/prograhammer/vue-pizza/wiki/Entry-and-Polyfills"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>  