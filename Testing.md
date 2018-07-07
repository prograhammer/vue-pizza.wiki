In this section of the tutorial we'll look at Unit and End-to-End testing...

### Setup Jest

#### Install Jest

```bash
npm install jest babel-jest vue-jest --save-dev
```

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

#### Setup Jest in package.json to compile Vue SFCs (single file components)




<a href="https://github.com/prograhammer/vue-pizza/wiki/Dev-Tools"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>  