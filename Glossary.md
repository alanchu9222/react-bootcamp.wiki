# Top 20 effective words for Front End Development in 2020
1. Immutable - the prop is immutable, the state is mutable
2. Pure function - has no state. For the same set of inputs, we get the same output. React function component is a good example.
3. One way data binding - data can only flow one way in react app. From parent to child. From View to Actions. Action to State. State to View. : [unidirectional flow](https://flaviocopes.com/react-unidirectional-data-flow/)
4. Isomorphic Website : [isomorphic website](https://medium.com/@ElyseKoGo/an-introduction-to-isomorphic-web-application-architecture-a8c81c42f59) An isomorphic app is a web app that blends a server-rendered web app with a single-page application. On the one hand, we want to take advantage of fast perceived performance and SEO-friendly rendering from the server.
5. Single Page App: (1) web application where data is loading asynchronously in the background when required rather than a page refresh. Example: travel guide, fetching location data, images, local information happens asynchronously without reloading the web page. (2) html is rendered in the browser or the client instead of the server
6. Webpack: module bundler: transpiling, tree shaking, minification, asset management, loader.
7. Mock refers to the wireframe
8. Component Tree - refers to react app - component heirarchy
9. [Deep copy shallow copy](https://we-are.bookmyshow.com/understanding-deep-and-shallow-copy-in-javascript-13438bad941c) - shallow copy - transfers the object pointer addresses. deep copy - transfers the contents of the objects refered to by the pointer.  
10. Render. When the state has been updated in React. The component will re-render. Note - the component has rerendered (specific) the UI has re-rendered (weak)
11. SEO - Search engines cannot index properly dynamic web pages generated through client side rendering
12. refs - Is used to get a reference to a DOM node in a react component.
13. What is redux : a predictable state container for javascript apps. 
14. Single source of truth - The data is edited only in one place.
15. Action - payload of information from react application to the store 
16. Edge case - a situation that arises at the maximum or minimum of the operating parameters


* [Edge Cases](https://medium.com/jeremy-gottfrieds-tech-blog/algorithms-common-edge-cases-in-js-ce35a2d47674) 

* Mock ![Mock](https://tech.small-improvements.com/wp-content/uploads/2017/01/screen-shot-2017-01-24-at-09-50-02.png)
* Component Tree ![Component Tree](https://tech.small-improvements.com/wp-content/uploads/2017/01/screen-shot-2017-01-24-at-09-50-06.png)
[Front End Language Example](https://tech.small-improvements.com/how-to-migrate-an-angularjs-1-app-to-react/)

# Glossary for Closure and Functional Programming
* Partial application is a function which has been applied to some, but not yet all of its arguments. In other words, it’s a function which has some arguments fixed inside its closure scope. A function with some of its parameters fixed is said to be partially applied.
* Currying is the process of taking a function with multiple arguments and turning it into a sequence of functions, each taking one argument.
[Currying](https://medium.com/javascript-scene/curry-and-function-composition-2c208d774983)
# Glossary for THIS keyword and Scope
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

# General Glossary
* Lexical Scoping - means that the scope of the variable of function is within the block it is defined in.
* [Object Literal](https://www.dyn-web.com/tutorials/object-literal/)
* A JavaScript object literal is a comma-separated list of name-value pairs wrapped in curly braces. Object literals encapsulate data, enclosing it in a tidy package. This minimizes the use of global variables which can cause problems when combining code.

* [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
```
var promise1 = new Promise(function(resolve, reject) {
  setTimeout(function() {
    resolve('foo');
  }, 300);
});

promise1.then(function(value) {
  console.log(value);
  // expected output: "foo"
});

console.log(promise1);
```
* .get('/api/items') makes a promise for .then(...)
```
export const getItems = () => dispatch => {
  dispatch(setItemsLoading());
  axios
    .get('/api/items')
    .then(res =>
      dispatch({
        type: GET_ITEMS,
        payload: res.data
      })
    )
    .catch(err =>
      dispatch(returnErrors(err.response.data, err.response.status))
    );
};
```
* Mongo connect: Promise - Example: 
```
.connect(db,{ useNewUrlParser: true,  useUnifiedTopology: true  })
.then(()=>{console.log("mongo db connected")})
.catch(err=>console.log(err))
```

* If you use the async keyword before a function definition, you can then use await within the function. When you await a promise, the function is paused in a non-blocking way until the promise settles. If the promise fulfills, you get the value back. If the promise rejects, the rejected value is thrown.

```
async function myFirstAsyncFunction() {
  try {
    const fulfilledValue = await promise;
  }
  catch (rejectedValue) {
    // …
  }
}
```

* Fetch [Fetch Reference](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
```
fetch('http://example.com/movies.json')
  .then(function(response) {
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
  });
```
* Disadvantage of Fetch
* One such difference is in how the two libraries treat HTTP error codes. When using Fetch, if the server returns a 4xx or 5xx series error, your catch() callback won’t be triggered and it is down to the developer to check the response status code to determine if the request was successful. Axios, on the other hand, will reject the request promise if one of these status codes is returned.
* Another small difference, which often trips up developers new to the API, is that Fetch doesn’t automatically send cookies back to the server when making a request. It’s necessary to explicitly pass an option for them to be included. 

* HOC - Higher Order Component [A function that takes a component, and returns another component](https://reactjs.org/docs/higher-order-components.html)

