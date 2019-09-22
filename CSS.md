* Default font size: 1rem = 16px (default html font size)
* To change 1rem size: redefine the font size for html tag
* 1em refers to the font size of the parent element

### box-sizing: Set the box size to include the borders.
```
* {
    box-sizing:border-box;
}
```
### Remove underline on anchor tags
* text-decoration: none;
### Navbar conventions
* z-index:2
* position:fixed

### Transitions
* transition all 0.5s ease-out
* all means the rule applies to both background and padding (all properties specified for the particular scope)
* ease means fast-slow-fast
* ease-out means fast-fast-slow
* ease-in means slow-slow-fast
* Note: alternatives to ease are linear and step
```
div {
  transition: all 0.5s ease;
  background: red;
  padding: 10px;
}
div:hover {
  background: green;
  padding: 20px;
}
```

### Browser prefixes
* Android/Safari/iOS/Chrome: -webkit-
* Firefox: -moz-
* Internet Explorer: -ms-
* Opera: -o-
