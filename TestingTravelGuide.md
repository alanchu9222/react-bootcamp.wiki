* [Forbes Lindsay](https://youtu.be/veb-xTGZulY)
* [Jeremy Fairbanks](https://youtu.be/Eakp29J38YA)
* [Coder Journey](https://www.youtube.com/watch?v=f6Uk0qS_Lho&yt=436s)
* [Static Analysis with ESLint](https://www.youtube.com/watch?v=A4-2LeGVgpw&list=PL0y7qCn3hjLYDugaAueot3gbRjH5kOOnS&t=53)
* [Javascript Testing with Jest](https://www.youtube.com/watch?v=A4-2LeGVgpw&list=PL0y7qCn3hjLYDugaAueot3gbRjH5kOOnS&t=53)
* [E2E Testing with Web Driver](https://www.youtube.com/watch?v=A4-2LeGVgpw&list=PL0y7qCn3hjLYDugaAueot3gbRjH5kOOnS&t=53)

# Test overview
1. End to End: Web Driver
2. Javascript: Enzyme - Jest/Mocha
3. Static Analysis: ES-Lint

# Seven Steps to Automate End to End Testing (Gianni Bruno)
1. Webdriver-v5
* Install runner plugin in vscode
* Create work folder on desktop - webdriverV5
```
npm i --save-dev webdriverio @wdio/cli mocha selenium-standalone 
@wdio/selenium-standalone-service
```
2. Create wdio config file
```
C:\Users\alan\Desktop\webDriverV5> ./node_modules/.bin/wdio config

=========================
WDIO Configuration Helper
=========================

? Where should your tests be launched? local
? Where is your automation backend located? On my local machine
? Which framework do you want to use? mocha
? Do you want to run WebdriverIO commands synchronous or asynchronous? sync
? Where are your test specs located? ./test/**/*.js
? Which reporter do you want to use? spec
? Do you want to add a service to your test setup? chromedriver
? What is the base url? http://www.webdriveruniversity.com
```
3. Setup Babel - to support ES6 Testscripts : https://webdriver.io/docs/babel.html
```
npm install --save-dev @babel/core @babel/cli @babel/preset-env @babel/register
```
* babel.config.js
```
module.exports = {
    presets: [
        ['@babel/preset-env', {
            targets: {
                node: 12
            }
        }]
    ]
}
```


# Seven Steps to Automate Javascript Testing
1. React, Jest, Jenkins
2.
3.
