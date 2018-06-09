Let's add a UI Framework of components to help speed up development and give the app a consistent look-and-feel.

### Install Vuetify

Vuetify is my favorite choice for Vue. It follows Google's Material Design specification (which means you can continue this spec with your own custom components). It's fast, clean, and I like the way the project creator thinks (I've had the pleasure of working with him on a menu feature in an older version).

```bash
$ npm install vuetify --save-dev
```

### Theme Colors

Vuetify has a nice way to setup theme colors. Just add to your `main.js`:

_main.js_
```js
// ...

// Vuetify
Vue.use(Vuetify, {
  theme: {
    primary: '#21CE99',
    secondary: '#D81B60',
    accent: '#805441'
  }
})
```

You can then match these colors with your own Stylus variables for other uses:

_src/styles/stylus/1-settings/variables.styl_
```stylus
$app-primary = #21CE99
$app-secondary = #D81B60
$app-accent = #805441
$app-success = #61B865
$app-light-grey = #E1E2E1
$app-error = #FF6666
```

### Vuetify Styles

Before we bring in Vuetify's styles, let's override one of its default settings to reduce app load size:

_src/styles/stylus/1-settings/vendor.styl_
```stylus
$color-pack = false // Let's save 30k
```

Now let's load Vuetify styles:

_src/styles/stylus/6-components/vendor.styl_
```stylus
@import '~vuetify/src/stylus/main'

.application.theme--light
  background: #FFFFFF
```

All the styles then are loaded eventually in `main.js`. See the **Styles** section of the wiki for more information.


<a href="https://github.com/prograhammer/vue-example-project/wiki/Vuex"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>  
