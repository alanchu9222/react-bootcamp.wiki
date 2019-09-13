ES-2015
* Replace callbacks with arrow functions - Example below: the inner function is a callback.
```
function first(){
  // Simulate a code delay
  setTimeout( function(){
    console.log(1);
  }, 500 );
}
```

* Template strings
```
  axios
    .delete(`/api/items/${id}`)
    .then(res =>
      dispatch({
        type: DELETE_ITEM,
        payload: id
      })
    )

```

* Set initial state in redux reducer using default argument assignment. [Example](https://redux.js.org/basics/reducers)
```
function todoApp(state = initialState, action) {
  // For now, don't handle any actions
  // and just return the state given to us.
  return state
}
```
* Destructuring & the spread operator [Ref1](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) [Ref2](https://codeburst.io/a-simple-guide-to-destructuring-and-es6-spread-operator-e02212af5831)

* Using the [Object Spread Operator In Redux](https://redux.js.org/recipes/using-object-spread-operator)
```
    case GET_ITEMS:
      return {
        ...state
      };
    case DELETE_ITEM:
      return {
        ...state,
        items: state.items.filter(item => item.id !== action.payload)
      };
```