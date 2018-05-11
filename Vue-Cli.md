## Install Vue Cli

```bash
$ sudo npm install -g vue-cli  # Install vue-cli globally.
$ vue init pwa vue-example-project # Init a project based on PWA template.
```
> Note: If you've already installed the cli before and when you init a new project you get the message: `A newer version of vue-cli is available`, then ctrl+c at the prompt and then: `sudo npm install vue-cli -g` to update (re-install) vue-cli to the latest version.

Here's what you'll enter on the prompts:

```
? Project name vue-example-project
? Project short name: vue-example
? Project description: A Vue.js project
? Author: David Graham <prograhammer@gmail.com>
? Vue build: runtime only
? Install vue-router? Yes
? Use ESLint to lint your code? Yes
? Pick an ESLint preset: Standard
? Setup unit tests with Karma + Mocha? No (we will use Jest instead)
? Setup e2e tests with Nightwatch? Yes
```

Then install the packages:

```
$ cd vue-example-project
$ npm install
```
<a href="https://github.com/prograhammer/vue-example-project/wiki/Visual-Studio-Code"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>