* Top 5 topics - Javascript
1. Event Delegation
2. Closure 
3. Hoisting
4. Method Borrowing: This: Bind, Apply, Call
7. Singleton: Object Creation
6. Currying: First Class Functions
7. ES6 Modules

# 1. Event Delegation
* What is?: Event delegation is adding an event listener to a parent element on the DOM rather than attaching it to each child element.

# 2. Closure
* What is a closure: Is a case of a inner function that is returned from an outer function. The inner function depends on values from the outer function. The data persists even after the outer function is closed. 
* What are common use cases for Closures
* Closures are frequently used in JavaScript for object data privacy, in event handlers and callback functions, and in partial applications, currying, and other functional programming patterns.
* Example Event Handler: A set of event handlers may be setup using a loop, such that the timer expires at different times depending on the loop variable
* Example Currying: A function will return a different set of configuration settings depending on some input variables, such as location, language and size of the system. A function is created from another function with the a parameter predetermined. This is one use case of closure 

* Refer to: file:///C:/work/MiniProjects/es6-data-privacy/index.html
Q1: What is the output of the following code. How to fix it?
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
* Output: Index: 4, element undefined (4 times)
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
Q2: What is the output of the following code. How to fix it?
```
for (var i = 0; i < 3; i++) {
  setTimeout(function() { alert(i); }, 1000 + i);
}
```
Q3: Write a function that will allow you to do this
```
var addSix = createBase(6);
addSix(10); // returns 16
addSix(21); // returns 27
```
Q4: Create a private counter using closures

*[Closure](https://medium.com/coderbyte/a-tricky-javascript-interview-question-asked-by-google-and-amazon-48d212890703)
# 3. Hoisting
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

# 4. This and method borrowing
* Explain how This works and how "this" is changed in ES6
### Implicit and Explicit Binding 
* [THIS: CALL: APPLY: BIND](https://tylermcginnis.com/this-keyword-call-apply-bind-javascript/)
* Methods: bind(), call(), apply
* Example method
```
    greet() {
      alert(`Hello, my name is ${this.name}`)
    }
```
1. Implicit Binding - The method is in an object that contains the variables this is referring to. "THIS" is the parent object.
```
user.greet();
```
2. Explicit Binding - The method is in a scope where the variable "THIS" is referring to does not exist. CALL() method is used to BIND an object to the method to supply it with the required variable.  Example: user is the object.
```
greet.call(user)
greet.call(user, arg0,arg1,arg2)
greet.apply(user, argArray)
```
* The APPLY() method allows the argument list to be passed in as an array
3. new Binding : the object created with a new method is "THIS" for the variables/functions it contains
```
const me = new user('Tyler',27)
```
### Lexical Binding
4. Lexical Binding
* Arrow functions allow the variables and functions within a given function to be lexically bound (i.e. the interpreter determines the scope based on where the function is declared)
* E.g. The functions in a react class component declared with arrow function does not need to be explicitly bound

5. window Binding
* When "THIS" is not defined within a scope or bound to another object. "THIS" refers to the global scope or WINDOW.
* In order for the the method to work. Declare the "THIS" variable as "WINDOW.<varname>"
```
window.age = 27

function sayAge () {
  console.log(`My age is ${this.age}`)
}
```
### Method Borrowing
* By using explicit binding, we can supply an object containing data E.g. "Name, DOB, Job" into another object containing the methods to process the data E.g. "CalculateAge, CreateGreeting"
```
const johnObject = new Person("John", 27, "dancer");
const recordHandler = new Processes(2019);
recordHandler.calculateAge.call(johnObject);
```
## Currying
* Currying is creating a function from another function with some preset parameters
* Jonas 169
 
# 5. Singleton Pattern
* In software engineering, the singleton pattern is a software design pattern that restricts the instantiation of a class to one "single" instance. This is useful when exactly one object is needed to coordinate actions across the system. 
* Object Creation - 4 ways
```
myObject=new Object();
var myObject={};
function MyObject() {}
var myObject = new MyObject();
var myObject = new function MyObject() {};

//you can test it as follows
alert(typeof(myObject)); 
```
* Prototypal inheritance means: ObjectB can inherit properties from ObjectA using the new keyword
```
objectA = {};
objectA.doSomething = function(){console.log("Hello there")} 
objectB = new objectA;
``` 