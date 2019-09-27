## \_\_proto\_\_
* When examining the gapi.auth2.getInstance().isSignedIn() there is no get() function even though we can call the get() function
* The reason? Inheritance. The get() function is specified in the \_\_proto\_\_ or the prototype of the function.
* Reference: grider.213@2:37


## High Order Array Methods
* array.forEach()
* 

## ES6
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
