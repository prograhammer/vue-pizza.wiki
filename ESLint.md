### Configure

The `.eslint.js` file holds the configuration for the linter. Most projects I've seen prefer the [Standard preset](https://standardjs.com) (a.k.a. the one without semi-colons) so I selected that for this project (from the Vue-cli). 

#### Recommended Vue Rules

Vue also has some recommended rules that you can add via the [eslint-plugin-vue](https://github.com/vuejs/eslint-plugin-vue) (which I've added to the package.json for this project). You can open up the `.eslint.js` file and notice all the additions I've added there (on top of what Vue-cli created).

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
