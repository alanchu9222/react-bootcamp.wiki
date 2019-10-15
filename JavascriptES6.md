### Whats the difference VAR and LET
1. Scoping: VAR is globally of function scoped. LET is blocked scoped {}
2. Hoisting: When hoisted to the top VAR has value= undefined. LET has value = Uninitialized. Use of LET before being defined result sin ERROR
* [LET vs VAR](https://dev.to/sarah_chima/var-let-and-const--whats-the-difference-69e)
* Since using LET is blocked scoped, there is better separation of namespaces. Better coding practice.
* Note: Hoisting is where variables and function declarations are moved to the top of the scope before execution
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
### Strings
* Template literals
```
console.log(`The name of this book is ${title} published by ${publisher} in the year ${year}`);
```
* startsWith - returns True or False
```
console.log(n.startsWith('J'));
console.log(n.endsWith('ith'));
console.log(n.includes('ohn'));
console.log(n.repeat(5));
```
### Arrays
* For-of
* [When to use forEach vs for-Of](https://stackoverflow.com/questions/50844095/should-one-use-for-of-or-foreach-when-iterating-through-an-array)
*
*
*
*


