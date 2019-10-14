### Rest Parameters
```
function isFullAge(...years) {
   years forEach(curr=>console.log((2016-curr)>=18));
}
isFullAge(1990,1999,1965);
```
* We can pass in a list and have it automatically converted to an array
* We can also separate the first argument from the array 
```
function isFullAge(limit,...years) {
   years forEach(curr=>console.log((2016-curr)>=18));
}
isFullAge(21, 1990,1999,1965);
```
### Data Privacy 
* Function scope vs Block Scope
* In ES5 an Immediately Invoked Function Expression (IIFE) is used to achieve data privacy
```
      (function() {
        var c = 10;
      })();
```
* In ES6 - use a block marked by curly braces
```
{
    var c = 10;
}
```

