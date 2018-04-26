### Configure

The `.eslint.js` file holds the configuration for the linter. Most projects I've seen prefer the [Standard preset](https://standardjs.com) (a.k.a. the one without semi-colons) so I've selected that for this example project. Vue also has some recommended rules that you can add via the [eslint-plugin-vue](https://github.com/vuejs/eslint-plugin-vue) (which I've added to the package.json for this project). You can open up the `.eslint.js` file and notice all the additions I've added there (on top of what Vue-cli created).

### Ignore File

You can tell ESLint to [ignore specific files and directories](http://eslint.org/docs/user-guide/configuring.html#ignoring-files-and-directories) by using an `.eslintignore` file in your project's root directory. The ignore pattern works just like .gitignore does:

```
build/*.js
config/*.js
```
