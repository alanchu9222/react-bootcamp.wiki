* Hoisting Interview Questions
* [Hoisting Ref](https://www.freecodecamp.org/news/function-hoisting-hoisting-interview-questions-b6f91dbc2be8/)
* Function declarations are hoisted. Function expressions are not. 
* Q1: What value is returned (ans: 8)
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
* Q2: 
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