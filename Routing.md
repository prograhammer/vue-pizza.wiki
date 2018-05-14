In this section of the tutorial we'll look at handling routing and using routes to reduce application load time.

### Configure Site Root Subfolder

If you are viewing this app via the live demo on Github, you will notice the domain name and subfolder: https://www.prograhammer.com/vue-example-project. The "vue-example-project" part of the URL must be configured in a few places. You'll need to update these places with your own subfolder (or "/" if at the root of your domain name):

#### Router Base

Update the base of your router:  

_src/router/index.js_
```js
// ...

/**
* The Router instance containing all the routes for the application.
*/
const router = new Router({
  base: '/vue-example-project',             // <-- update here
  mode: 'history',
  routes: routes.map(route => ({
    name: route.name,
    path: route.path,
    component: route.component,
    beforeEnter: route.isPublic ? null : guardRoute
  }))
})
```

#### Build Config AssetsPublicPath

Update your build config's assetsPublicPath: 

_build/config/index.js_

```js
// ...

module.exports = {
  build: {
    env: require('./prod.env'),
    index: path.resolve(__dirname, '../dist/index.html'),
    assetsRoot: path.resolve(__dirname, '../dist'),
    assetsSubDirectory: 'static',
    assetsPublicPath: '/vue-example-project/',    // <-- update here
```
#### Dev Config Proxy Work-Around

We also need to simulate the sub-folder when we run the dev server. Unfortunately we can't just update the `assetsPublicPath` here. So as a work-around we can just add another proxy rule: 

_build/config/index.js_

```js
// ...

dev: {
  env: require('./dev.env'),
  port: 8080,
  autoOpenBrowser: true,
  assetsSubDirectory: 'static',
  assetsPublicPath: '/',
  proxyTable: {
    '/vue-example-project/*': {                        // <-- update here
        target: 'http://localhost:[port]/',
        pathRewrite: { '^/vue-example-project': '' },  // <-- update here
    },
```

### Install VueRouter

VueRouter was installed from the VueCli PWA template, however, if you want to install it manually you can with:

```bash
$ npm install vue-router --save-dev
```

### Setup Routing

#### Router

Let's create a file that will export a new Router instance and also setup a route guard for authenticated routes: 

_src/http/router.js_ 

```js
import Vue from 'vue';
import Router from 'vue-router';
import routes from './routes';

Vue.use(Router)

/**
* Guard the route from unauthorized users.
*
* @param  {Route}    to   The route we want to access.
* @param  {Route}    from The route from which we are coming from.
* @param  {Function} next Callback for passing a route to be called next.
* @return {void}
*/
function guardRoute (to, from, next) {
  // work-around to get to the Vuex store (as of Vue 2.0)
  const auth = router.app.$options.store.state.auth

  if (!auth.isLoggedIn) {
    next({path: '/login', query: { redirect: to.fullPath }})
  } else {
    next()
  }
}

/**
* The Router instance containing all the routes for the application.
*/
const router = new Router({
  base: '/vue-example-project',
  mode: 'hash',
  routes: routes.map(route => ({
    name: route.name,
    path: route.path,
    component: route.component,
    beforeEnter: route.isPublic ? null : guardRoute
  }))
})

export default router 
```

#### Routes

Now the routes:

_src/http/routes.js_

```js
/**
 * Every route becomes a chunk, loaded only when used.
 * Reduces size of initial App load.
 */
const routes = [
  {
    name: 'login',
    path: '/login',
    component: () => import(/* webpackChunkName: "login" */ '@/features/login/main.vue'),
    title: 'Login',
    layout: 'NoAuthLayout',
    isPublic: true
  },
  {
    name: 'dashboard',
    path: '/',
    component: () => import(/* webpackChunkName: "dashboard" */ '@/features/dashboard/main.vue'),
    title: 'Dashboard',
    layout: 'DefaultLayout',
    isPublic: false
  },
  {
    name: 'account',
    path: '/account',
    component: () => import(/* webpackChunkName: "account" */ '@/features/account/main.vue'),
    title: 'Account',
    layout: 'DefaultLayout',
    isPublic: false
  }
]
```
### Webpack 3 Chunk Naming

With Webpack 3 we can give names to the chunks created from the routes: 

_build/webpack.prod.conf.js_

```js
output: {
  path: config.build.assetsRoot,
  filename: utils.assetsPath('js/[name].[chunkhash].js'),
  chunkFilename: utils.assetsPath('js/[name].[chunkhash].js')
},
```

<a href="https://github.com/prograhammer/vue-example-project/wiki/Styles"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>   