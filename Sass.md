*  Folder structure
* Root - dist - index.html
*      - scss - main.scss
* npm init
* npm install node-sass
* Modify package.json
```
  "scripts": {
    "sass": "node-sass -w scss/ -o dist/css/ --recursive"
  },
```
* npm run sass
* Note: node-sass will watch main.scss for changes
* When change is detected the corresponding file will be updated in /dist/css i.e. in this case main.css
* Note: The css file is linked in the "head" of the html files concerned
