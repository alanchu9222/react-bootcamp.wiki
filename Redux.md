**Store**
* Stores the state of React Components
* Receives an Action from the Action Creator
* Sends the action and associated current state to the Reducer 
* State is immutable (cannot be modified) - It is recreated by the reducer
* Only way to change the store is via an action from Action Creator

**Reducer**
* Pure function
* Takes the current state and action: and returns the new state to the store
* Gets requests from the store to determine a new state

**Action Creator**
* Receives a state change request from React Component
* Dispatches an Action to the Store

**Thunk**
* Allows call to dispatch directly so that it can be used for async requests
*
*

# Usage Example - Getting JSON data from external API and loading the response to the Store

## App.js
```
import store from './store'
...
class App extends React.Component {
  render() {
    return (
      <Provider store = {store}>
        ...
      </Provider>
    )
  }
}
```
## create store.js - BOILER PLATE
```
import {provider} from 'react-redux';
import {createStore, applyMiddleware} from 'redux';
import {thunk} from 'thunk'
const initialState={}
const middleware=[thunk]
const store = createStore(rootReducer,initialState,applyMiddleware(...middleware))
export default store;
```
## create folder reducers - BOILER PLATE
### create file: reducers/index.js
```
import {combineReducers} from 'redux'
import postReducer from './postReducer'

export default combineReducers({
  posts: postReducer
})
```
### create file: reducers/postReducer.js (Example Reducer)
* **initialState: items[] and item {} are state information loaded into the store**
* Note that the action.type and action.payload corresponds to the specification in the **postActions.js**
```
import {FETCH_POSTS, NEW_POSTS} from '../actions/types'
const initialState = {
  items:[],
  item:{}
}

export default function (state=initialState, action) {
  switch(action.type) {
    case FETCH_POSTS:
        return {
            ...state,
            items: action.payload
        }
    case NEW_POST:
    default:
       return state;
  }
}
```
## create folder actions
### create file: actions/types.js (Example Action Types)
```
export const FETCH_POSTS="FETCH_POSTS"
export const NEW_POSTS="NEW_POSTS"
```
### create file: actions/**postActions.js** (Example Action)
```
import {FETCH_POSTS, NEW_POSTS} from './types'

export function fetchPosts() {
  return function(dispatch){
    fetch(https://jsonplaceholder.typicode.com.posts)
    .then(res=>res.json())
    .then(posts=>dispatch({
       type: FETCH_POSTS,
       payload: posts
    }));
  }
}
```
* ES6 version
```
import {FETCH_POSTS, NEW_POSTS} from './types'

export const fetchPosts = () => dispatch => {
    fetch(https://jsonplaceholder.typicode.com.posts)
    .then(res=>res.json())
    .then(posts=>dispatch({
       type: FETCH_POSTS,
       payload: posts
    })
  );
}
```
## Update the React Component: components/post.js (Example React Component)
```
import {connect} from 'react-redux'
import {fetchPosts} from '../actions/postActions'
...
export default connect(null, {fetchPosts})(Posts)
```
* Notice the old format was 
```
export default Posts
```
### Example call to trigger an Action below: components/post.js
```
componentWillMount(){
this.props.fetchPosts();
}
``` 
* Note: Action Creator is a prop of the component
* Note: 

**Hooks**
* [Hooks](https://reactjs.org/docs/hooks-intro.html)

**Patterns**

* [Hooks](https://reactjs.org/docs/hooks-intro.html)
* [Hooks](https://reactjs.org/docs/hooks-intro.html)

**Components**

* [Hooks](https://reactjs.org/docs/hooks-intro.html)
* [Hooks](https://reactjs.org/docs/hooks-intro.html)

# Redux Example Project
[Redux Example Project](https://github.com/bradtraversy/mern_shopping_list)
## Install redux in the client folder
* npm install redux redux-thunk react-redux

# Reference

[Redux Crash Course](https://www.youtube.com/watch?v=93p3LxR9xfM) 
* Start at 22:00 mins