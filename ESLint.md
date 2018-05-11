### Configure

The `.eslintrc.js` file holds the configuration for the linter. Most projects I've seen prefer the [Standard preset](https://standardjs.com) (a.k.a. the one without semi-colons) so I selected that for this project (from the Vue-cli). 

_eslintrc.js_
```js
// http://eslint.org/docs/user-guide/configuring

module.exports = {
  root: true,
  parserOptions: {
    parser: 'babel-eslint',
    sourceType: 'module'
  },
  env: {
    browser: true,
    jest: true
  },
  globals: {
    utils: true
  },
  // https://github.com/feross/standard/blob/master/RULES.md#javascript-standard-style
  // https://github.com/vuejs/eslint-plugin-vue
  extends: [
    'standard',
    'plugin:vue/recommended'
  ],
  // required to lint *.vue files
  plugins: [
    'vue'
  ],
  // add your custom rules here
  'rules': {
    // allow paren-less arrow functions
    'arrow-parens': 0,
    // allow async-await
    'generator-star-spacing': 0,
    // allow debugger during development
    'no-debugger': process.env.NODE_ENV === 'production' ? 2 : 0
  }
}

```

#### Recommended Vue Rules

Vue also has some recommended rules that you can add via the [eslint-plugin-vue](https://github.com/vuejs/eslint-plugin-vue) (which I've added to the package.json for this project):

```
$ npm install eslint-plugin-vue --save-dev 
```

#### Visual Studio Code

Make sure you have added the [ESLint extension for VS Code](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint). You also need to add Vue to the `eslint.validate` setting in your `.vscode/settings.json` file. See the [Visual Studio Code page](https://github.com/prograhammer/vue-example-project/wiki/Visual-Studio-Code) of this wiki for more info.

### Ignore File

You can tell ESLint to [ignore specific files and directories](http://eslint.org/docs/user-guide/configuring.html#ignoring-files-and-directories) by using an `.eslintignore` file in your project's root directory. The ignore pattern works just like .gitignore does:

```
build/*.js
config/*.js
```
<a href="https://github.com/prograhammer/vue-example-project/wiki/Folder-Structure"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>