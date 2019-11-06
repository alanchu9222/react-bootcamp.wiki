### Using @ when refering to package names
* [NPM SCOPE](https://docs.npmjs.com/misc/scope)
* When used in package names, scopes are preceded by an @ symbol and followed by a slash, e.g.
```
npm i --save-dev webdriverio @wdio/cli mocha selenium-standalone 
@wdio/selenium-standalone-service
```
* Scopes are a way of grouping related packages together, and also affect a few things about the way npm treats the package.
* Each npm user/organization has their own scope, and only you can add packages in your scope. This means you don’t have to worry about someone taking your package name ahead of you. Thus it is also a good way to signal official packages for organizations.


