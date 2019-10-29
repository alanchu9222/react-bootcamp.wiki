## Sass Workflow
* Refer to modern portfolio project
* npm run sass
* This will run node-sass to watch the scss folder
* Any file changes in the scss folder will trigger the sass to rebuild all the css files

## Sass Features
### 1. Partial files
```
// the following partials will compile into one CSS file
@import 'globals';
@import 'type';
@import 'images';
@import 'header';
@import 'nav';
@import 'page';
@import 'footer';
```
* Note the partials files are named with underscore prefix:
```
_header.scss
```
### 2. Nesting
* Standard selectors
```
.parent {
  display: block;
 
  .child {
    color: #fff;
  }
}
```
* Pseudo selectors
```
a {
  color: #369;
  text-decoration: none;
 
  &:hover {
    color: #666;
    text-decoration: underline;
  }
 
  &:active {
    outline: 0;
  }
}
```
* Media queries
```
.box {
  width: 33%;
  @media screen and (max-width: 600px) {
    width: 100%;
  }
}
```
### 3. Variables - manage colors, adjust colors: lighten, perform calculations: percentage
```
$light-blue: #176BEC
darken($color, $amount) 
rgba($color, $alpha)
lighten($light-blue, 10%) 
percentage($width/$height);
```
Note: An RGBA color value is specified with: rgba(red, green, blue, alpha). The alpha parameter is a number between 0.0 (fully transparent) and 1.0 (fully opaque).
### 4. Minification - SASS combines all CSS in the project into one single minified CSS file.
### 5. Mixins
```
@mixin easeOut {
  transition: all 0.5s ease-out;
}
```
```
    a {
      padding: 0.4rem;
      &:hover {
        color: $secondary-color;
        @include easeOut();
      }
    }
```
### 6. For Loops
```
@for $x from 1 through 4 {
  .nav-item:nth-child(#{$x}) {
    transition-delay: $x * 0.1s;
  }
}

```
### 7. Functions
* Define function in SCSS
```
// Set Text Color
@function set-text-color($color) {
    @if (lightness($color) > 40) {
      @return #000;
    } @else {
      @return #fff;
    }
  }
```
* Use function in the SCSS
```
@import "config"; // The function is defined in the file '_config.scss'
body {
  color:set-text-color($primary-color);
}

```
# Quick Start
### Folder structure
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
* From VSCode - run with live server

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
* Lighten the background color and make it transparent
```
background-color: rgba(lighten($primary-color, 2), 0.5);
```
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
# Newbie Pitfalls
* Example below refers to 
```
<h3 class="lg-heading"> and <h3 class="sm-heading"> 
```
```
// Headings
h3 {
  margin: 0;
  font-weight: 400;
  &.lg-heading {
    font-size: 6rem;
  }
  &.sm-heading {
    margin-bottom: 32px;
  }
}
```
* Common error 
```
h3 {
...
  .lg-heading {...}
  .sm-heading {...}
}
```
* Above case incorrectly assumes the following html:
```
<h3> 
<div class="lg-heading"></div>
</h3> 
<h3> 
<div class="sm-heading"></div>
</h3>
```

### '&' operator and nesting in SASS
* Html
```
     <nav class="menu">
        <div class="menu-branding">
          <div class="portrait"></div>
        </div>
        <ul class="menu-nav">
        </ul>
     </nav>
```
* SASS
```
.menu {
  &.show {
    visibility: visible;
  }
  &-branding,
  &-nav {
    ...
  }
```
# Responsive design
```
@mixin mediaSm {
  @media screen and (max-width: 500px) {
    @content;
  }
}

@mixin mediaMd {
  @media screen and (max-width: 768px) {
    @content;
  }
}

@mixin mediaLg {
  @media screen and (min-width: 769px) and (max-width: 1170px) {
    @content;
  }
}

@mixin mediaXl {
  @media screen and (min-width: 1171px) {
    @content;
  }
}

```
* Usage example below.
```
// Widescreens
@include mediaXl {
  .projects {
    grid-template-columns: repeat(4, 1fr);
  }
}

// Desktops & Laptops
@include mediaLg {
  .projects {
    grid-template-columns: repeat(3, 1fr);
  }
}
```