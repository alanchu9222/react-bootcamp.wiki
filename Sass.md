*  Folder structure
```
 Root - dist - index.html
             - css --- css files
             - js --- javascript files
      - scss - main.scss
      - node-modules --- node modules
```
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

# SCSS
* To reference a class of a tag e.g. lg-heading
```
<h1 class="lg-heading">Alan <span class="text-secondary">Chu</span></h1>
```
* Nesting examples below
```
h1 {
  &.lg-heading {
    font-size: 6rem;
  }
}
```
* Nesting of a tag inside a div
```
.icons {
  margin-top: 1rem;
  a {
    padding: 0.4rem;
    &:hover {
      color: $secondary-color;
    }
  }
}
```

* background-color: lighten($primary-color,2)
### Reusable snippets
* @mixin - definition
```
@mixin easeOut {
  transition: all 0.5s ease-out;
}
```
* @mixin - usage
```
@include easeOut();
```