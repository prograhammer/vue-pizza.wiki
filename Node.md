## Why Node 8?

_Node 8_ is in LTS now and ships with _NPM 5_ (see below to update to _NPM 6_) which is much faster (which means you don't have to use `yarn` anymore).

## Install Node 8 and NPM 6

```shell
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

The nodejs package contains the nodejs binary as well as npm, so you don't need to install npm separately. However, in order for some npm packages to work (such as those that require compiling code from source), you will need to install the build-essential package:

```shell
$ sudo apt-get install -y build-essential
```

> Update: It looks like NPM 6.0 is out! Update it with: `sudo npm i -g npm`

<a href="https://github.com/prograhammer/vue-example-project/wiki/Vue-Cli"><img src="http://www.clker.com/cliparts/8/8/h/G/d/W/next-page-button-md.png" width="100"></a>
