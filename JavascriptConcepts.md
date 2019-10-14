* Top 5 topics - Javascript
1. Event Loop
2. Closure 
3. Hoisting
4. Method Borrowing
5. Module Pattern
# Closure
```
// interviewer: what will the following code output?
const arr = [10, 12, 15, 21];
for (var i = 0; i < arr.length; i++) {
  setTimeout(function() {
    console.log('Index: ' + i + ', element: ' + arr[i]);
  }, 3000);
}
```
* Four functions are created. The functions have access to the outer scope when timer expires after 3 seconds.
* All expire at around the same time
* Index: 4, element undefined
* Index: 4, element undefined
* Index: 4, element undefined
* Index: 4, element undefined
* Note: Practice Solution 2
* Solution 1
```
const arr = [10, 12, 15, 21];
for (let i = 0; i < arr.length; i++) {
  // using the ES6 let syntax, it creates a new binding
  // every single time the function is called
  // read more here: http://exploringjs.com/es6/ch_variables.html#sec_let-const-loop-heads
  setTimeout(function() {
    console.log('The index of this number is: ' + i);
  }, 3000);
}
```
* Note: With ES6 a new binding is created every time the function is called.

* Solution 2
```
const arr = [10, 12, 15, 21];
for (var i = 0; i < arr.length; i++) {
  // pass in the variable i so that each function 
  // has access to the correct index
  setTimeout(function(i_local) {
    return function() {
      console.log('The index of this number is: ' + i_local);
    }
  }(i), 3000);
}
```
* Note: Practise the IIFE pattern
 
*[Closure](https://medium.com/coderbyte/a-tricky-javascript-interview-question-asked-by-google-and-amazon-48d212890703)
# Hoisting
* Hoisting Interview Questions
* [Hoisting Ref](https://www.freecodecamp.org/news/function-hoisting-hoisting-interview-questions-b6f91dbc2be8/)
* Function declarations are hoisted. Function expressions are not. 
* Q1a: What value is returned (ans: 8)
```
function foo()
{    
	function bar() {        
		return 3;    
	}    
	return bar();    
	function bar() {        
		return 8;    
	}
} 

alert(foo());
```
* Q1b: What value is returned (ans: 3)
```
alert(foo());
function foo() { 
	var bar = function() {
    		return 3;  
	};  
	return bar(); 	 
	var bar = function() {    
		return 8;  
	};
}
```

* Q2: “TypeError: hoisted is not a function”. Explain Why?
```
function parent() {    
    var hoisted = "I'm a variable";    
    function hoisted() {        
       return "I'm a function";    
    }    
    return hoisted(); 
}
console.log(parent());
```
* Reason: The function has the same IDENTIFIER as the variable. The function supercedes the variable to use the IDENTIFIER "hoisted"
* When the code var hoisted = "I am a variable" is executed, the interpreter is expecting a function. Hence the error.

* Q3: “Original value was: undefined”, “New value is: bar”
```
var myVar = 'foo';

(function() 
{  console.log('Original value was: ' + myVar);  
var myVar = 'bar';  
console.log('New value is: ' + myVar);
})();
```
* This is an IIFE
* The declaration of myVar is hoisted to the top and given the value of undefined. Hence the output.