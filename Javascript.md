# Concepts
### Method borrowing
* Note: the function is defined inside the object
```
var john = {
  name: "john",
  age:30,
  job:"teacher",
  presentation: function(style, timeofday){
    if(style === 'formal'){
      console.log('Good '+timeofday+' ladies and gentlemen i am '+this.name+" my job is "+ this.job+" My age is  "+this.age);
    } else{
      console.log("hey whats up!  i am "+this.name+" my job is "+ this.job+" My age is  "+this.age);
    }
  } 
}

var emily = {
  name:"emily",
  age:"35",
  job:"designer"
}
john.presentation.call(emily,"formal","morning");
john.presentation.apply(emily,["formal","morning"]);
```
### What is Currying
[Currying is a technique of evaluating function with multiple arguments, into sequence of function with single argument.](https://codeburst.io/currying-in-javascript-ba51eb9778dc)
```
Transform add(1,2,3) into add(1)(2)(3) 
```
* No Curry
```
var greet = function(greeting, name) {
  console.log(greeting + ", " + name);
};
greet("Hello", "Heidi"); //"Hello, Heidi"
```
* greetCurried is a curry function
```
var greetCurried = function(greeting) {
  return function(name) {
    console.log(greeting + ", " + name);
  };
};
```
* The curried function allows creation of new functions: with part of original arguments fixed in (closure)
```
var greetHello = greetCurried("Hello");
greetHello("Heidi"); //"Hello, Heidi"
greetHello("Eddie"); //"Hello, Eddie"
```
* The curry function allows the function to be called with two sets of parenthesis
```
greetCurried("Hi there")("Howard"); //"Hi there, Howard"
```
* Why?
* Note: Comes with method borrowing
```
var emilyFormal = john.presentation.bind(emily,"formal");
emilyFormal("morning");
```
* Example of currying
```
log(new Date(), "DEBUG", "some debug"); // log(a, b, c)
log(new Date())("DEBUG")("some debug"); // log(a)(b)(c)

// logNow will be the partial of log with fixed first argument
let logNow = log(new Date());

// use it
logNow("INFO", "message"); // [HH:mm] INFO message
```
### What is a Closure
* Any function to have access to the scope in which it was created, indefinitely.
```
    //         ____________Immediately invoked function expression (IIFE)________
    //         |                                                                |
    //         |      Scope Retained for use       Function as a return value   |
    //         |   only by the returned function   |  (assigned to func)  |     |
    //         |             |            |        |                      |     |
    //         v             v            v        v                      v     v
    var func = (function() { var a = 'val'; return function() { alert(a); }; })();
```
* Closure example: Returning an event handler
```
function createHandler(n) {
	return function() {
		alert('you clicked ' + n);
	}
}
                
for(var i=0; i<btn.length; i++) {
	btn[i].addEventListener('click', createHandler(i));
}
```
### What is a Function
* Mapping - input arguments to produce an output
* Procedure - perform a sequence of steps
* IO - perform IO

## Javascript
* JavaScript is a bit like The Faceless Men of the programming world.
It can be Asynchronous. It can be Functional. It can be Object-oriented. It can be Client-side. It can be Server-side. The list goes on.
## Javascript Arrays

* Create a new one with size nine and initial value = 0
```
var arrau = new Array(9)(0);
```
* Array functions in general: does not mutate the values
* following does not work
```
arrayTest = new Array(9)(0);
for (a in arrayTest) {
  a = 10;
}
```
## Explanation of the Event Loop
* Best reference - Jonas 121
* [Event Loop](https://blog.sessionstack.com/how-javascript-works-event-loop-and-the-rise-of-async-programming-5-ways-to-better-coding-with-2f077c4438b5)
```
The Event Loop has one simple job — to monitor 
the Call Stack and the Callback Queue. If the 
Call Stack is empty, it will take the first event 
from the queue and will push it to the Call Stack, 
which effectively runs it.
```

## Explanation Callback Hell
* An async function has input arguments and a Callback Function.
* This when nested, leads to callback hell.
```
const makeBurger = nextStep => {
  getBeef(function (beef) {
    cookBeef(beef, function (cookedBeef) {
      getBuns(function (buns) {
        putBeefBetweenBuns(buns, beef, function(burger) {
          nextStep(burger)
        })
      })
    })
  })
}

// Make and serve the burger
makeBurger(function (burger) => {
  serve(burger)
})
```

```
const makeBurger = () => {
  return getBeef()
    .then(beef => cookBeef(beef))
    .then(cookedBeef => getBuns(beef))
    .then(bunsAndBeef => putBeefBetweenBuns(bunsAndBeef));
};

// Make and serve burger
makeBurger().then(burger => serve(burger));
```
* Use of promises
```
const getBeefPromise = _ => {
  const fridge = leftFright;
  const beef = getBeefFromFridge(fridge);
  
  return new Promise((resolve, reject) => {
    if (beef) {
      resolve(beef);
    } else {
      reject(new Error(“No more beef!”));
    }
  });
};

const cookBeefPromise = beef => {
  const workInProgress = putBeefinOven(beef);
  
  return new Promise((resolve, reject) => {
    setTimeout(function() {
      resolve(workInProgress);
    }, 1000 * 60 * 20);
  });
};```
```
## \_\_proto\_\_
* When examining the gapi.auth2.getInstance().isSignedIn() there is no get() function even though we can call the get() function
* The reason? Inheritance. The get() function is specified in the \_\_proto\_\_ or the prototype of the function.
* Reference: grider.213@2:37

### What is a mixin
* [Mixin](https://javascript.info/mixins)

## High Order Array Methods
* array.forEach()
* 

## Asynchronous function: caller example - synchronous
* An asynchronous function is a function which operates asynchronously via the event loop
* It comes with a promise: that a result will be returned in the future.
* When a function is declared with async. It expects a Promise at the points marked by await
* Note: await is blocking the code
* When await is removed, the functions that are called are executed concurrently
```
var resolveAfter2Seconds = function() {
  console.log("starting slow promise");
  return new Promise(resolve => {
    setTimeout(function() {
      resolve("slow");
      console.log("slow promise is done");
    }, 2000);
  });
};

var resolveAfter1Second = function() {
  console.log("starting fast promise");
  return new Promise(resolve => {
    setTimeout(function() {
      resolve("fast");
      console.log("fast promise is done");
    }, 1000);
  });
};

var sequentialStart = async function() {
  console.log('==SEQUENTIAL START==');

  // 1. Execution gets here almost instantly
  const slow = await resolveAfter2Seconds();
  console.log(slow); // 2. this runs 2 seconds after 1.

  const fast = await resolveAfter1Second();
  console.log(fast); // 3. this runs 3 seconds after 1.
}
```
### Caller example:Asynchronous/Concurrent
* To catch the return value of an ASYNC CALL, Use the .then() extension
* async/await is not required
```
// This function does not handle errors. See warning below!
var parallelPromise = function() {
  console.log('==PARALLEL with Promise.then==');
  resolveAfter2Seconds().then((message)=>console.log(message));
  resolveAfter1Second().then((message)=>console.log(message));
}
```
### Async is only required if followed by Await
* Async functions enable us to write promise based code as if it were synchronous, but without blocking the execution thread.

### Promise - resolve
```
var resolveAfter1Second = function() {
  console.log("starting fast promise");
  return new Promise(resolve => {
    setTimeout(function() {
      resolve("fast");
      console.log("fast promise is done");
    }, 1000);
  });
};
```
* The promise has a "resolve" value that is returned on a successful outcome
* The "resolve" value is collected by the .then() block attached to the caller function

### Promise - reject
```
var willIGetNewPhone = new Promise(
    function (resolve, reject) {
        if (isMomHappy) {
            var phone = {
                brand: 'Samsung',
                color: 'black'
            };
            resolve(phone); // fulfilled
        } else {
            var reason = new Error('mom is not happy');
            reject(reason); // reject
        }

    }
);
```
* A 'reject' value is returned on the unsuccessful outcome as an "error"
* The "error" is caught by the .catch() block attached to the caller function. 

# ES6
### Convert Object into and Array
* Object.values() returns an array of values specified by the Object Field specified in the argument
* Grider 250
```
Object.values(state.streams)
```

### Key interpolation Syntax
```
export default (state = {}, action) => {
  switch (action.type) {
    case FETCH_STREAM:
      return { ...state, [action.payload.id]: action.payload };
    default:
      return state;
  }
};

```

### Destructuring in Redux Form
* Form is declared as follows. Notice the mapping of an input component to each field in the form
```
  render() {
    return (
      <form>
        <Field name="title" component={this.renderInput} label="Enter Title" />
        <Field
          name="description"
          component={this.renderInput}
          label="Enter Description"
        />
        <button className="ui button primary">Submit</button>
      </form>
    );
  }
```
* Old way
```
  renderInput(formProps) {
    return (
      <input
        onChange={formProps.input.onChange}
        value={formProps.input.value}
      />
    );
  }
```
* With destructuring
```
  renderInput(formProps) {
    return <input {...formProps.input} />;
  }
```
* Destructuring the form input to further simplify the code
```
  renderInput({input}) {
    return <input {...input} />;
  }
```
### Destructuring for Reducers in Redux
* When passing a prop into a function: pass in the individual props as a destructured list.
* Example: { firstName, lastName, email, doSomethingAmazing } instead of passing in props
```
import React from "react";
const Row = ({ firstName, lastName, email, doSomethingAmazing }) => (
  <div>
    <div>
      <span>First Name: {firstName}</span>
    </div>
    <div>
      <span>Last Name: {lastName}</span>
    </div>
    <div>
      <span>Email: {email}</span>
    </div>
    <button onClick={doSomethingAmazing}>Click me</button>
  </div>
);
```
* [Destructuring for Cleaner Code](https://dev.to/arnas/destructuring-react-props-for-the-cleaner-code-293)
* When declaring an object literal with keys that match variables: Just declare the key. No need to declare key:variable
* Example: the following return can be { make, model, value}
```
function getCar(make, model, value) {
    return {
        make: make,
        model: model,
        value: value
    };
}
```
# Basic Javasecript
* Initialise an array
```
  let dpPositions = new Array(numbers.length).fill(false);
```
* 2D Arrays (Matrix)
```
  let dpMatrix = [];
  for (let x = 0; x < m; x++) {
    dpMatrix.push(new Array(n).fill(0));
  }
```
* To access values in 2D Matrix
```
dpMatrix[row][col]
```
* Maximum of two numbers
```
Math.max(num1,num2)
```
* Creating a new entry in the hashmap: for counting the number of entries
```
hashMap['newKey'] = (hashMap['newKey']||0) + 1
```
