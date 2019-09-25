# Deploy any front end application on github pages
```
cd project-folder
npm -i gh-pages
```
* Insert one entry into package.json
```
  "homepage":"https://alanchu.github.io/<name-of-repo>",
```
* Insert deploy script
```
  "scripts": {
    "sass": "node-sass -w scss/ -o dist/css/ --recursive",
    "deploy": "gh-pages -d dist"
  },
```
* npm run deploy
* Check the page : https://alanchu.github.io/<name-of-repo>