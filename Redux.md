## Redux - Action Creators for Asynchronous Events
### Redux Cycle without Middleware: Grider 163 - Synchronous Events
* Action Creator - Action - dispatch - Reducers - State
* Reducers handle ONLY a plain object: {type, payload}
### Redux Cycle with Middleware: Grider 164 - Asynchronous Events
* Action Creator - Action - dispatch - MiddleWare - Reducers - State
* Middleware will handle a function(dispatch, getState)
* dispatch() is the function to send actions to all the middlewares and eventually the reducers. To Change Any State in the System.
* getState() is a function that will get the state of all the reducers. To get the state in the System.
* The ACTION CREATOR can access the entire STORE and use the information when Event handling 
* Example: Grider 252
```
export const createStream = formValues => async (dispatch, getState) => {
  const {userId} = getState().auth;
  const response = await streams.post("/streams", {...formValues, userId});
  dispatch({ type: CREATE_STREAM, payload: response.data });
};
```
### Redux Cycle with Redux Thunk: Grider 165
* Redux Thunk Cycle
1. Is the Action an Object or a Function?
2. If Plain Object do nothing: dispatch it to Redux-Reducers: If Function then: make the async request
3. When the Response is completed, dispatch a Plain object to Redux-Reducers 

### Application of Redux Thunk: Grider 166
* src/index.js
1. import { applyMiddleware }
2. import thunk
3. const store = createStore(reducers, applyMiddleware(thunk))
```
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore, applyMiddleware } from "redux";
import thunk from 'redux-thunk';

import App from "./components/App";
import reducers from "./reducers";

const store = createStore(reducers, applyMiddleware(thunk))

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```
**Action Creators Synchronous action**
```
export const fetchPosts = () => {
  return {
    type: "FETCH_POSTS",
    payload: response
  };
};
```
**Action creators - Asynchronous action - with thunk middleware**
```
import jsonPlaceholder from "../apis/jsonPlaceholder";
export const fetchPosts = () => {
  return async function(dispatch, getState) {
    const response = await jsonPlaceholder.get("/posts");
    dispatch({ type: "FETCH_POSTS", payload: response });
  };
};
```
* Json Placeholder example code
```
import axios from "axios";
export default axios.create({
  baseURL: "https://jsonplaceholder.typeicode.com"
});
```
* Note: dispatch will get a value when the response is obtained sometime in the future
* **Refactored action creator with ES6**
```
import jsonPlaceholder from "../apis/jsonPlaceholder";
export const fetchPosts = () => async dispatch => {
  const response = await jsonPlaceholder.get("/posts");
  dispatch({ type: "FETCH_POSTS", payload: response });
};
```
* Example usage of the Action Creator - Grider 160
```
import React from "react";
import {connect} from 'react-redux'
import {fetchPosts} from '../actions'
class PostList extends React.Component {
  componentDidMount() {
    this.props.fetchPosts();
  }
  render() {
    return <div>PostList</div>;
  }
}
export default connect(null, {fetchPosts:fetchPosts})(PostList);
``` 
# Design of Redux Store
### Rules of Reducer - Grider 168 to 173
* Must return any value besides undefined
* Produces state from previous state PLUS an action 
* Reducers are self contained
* Must not mutate the state

* Note: this means the reducer does not
1. Get input from user
2. Request data from API
3. Read from a file in the storage
* Note: the reducer is a pure function: Given the same input, will always return the same output.
* Note: the reducer = (state=Initial_state, action)=> {}
* Note: instead of mutating the state, return the new state so that the Application will trigger an update
* Rules for implementing reducers
![Reducers](https://github.com/alanchu9222/react-bootcamp/blob/master/reducers.png)
* Example of a reducer: src/reducer/authReducer.js
```
import { SIGN_IN, SIGN_OUT } from '../actions/types';

const INTIAL_STATE = {
  isSignedIn: null,
  userId: null
};

export default (state = INTIAL_STATE, action) => {
  switch (action.type) {
    case SIGN_IN:
      return { ...state, isSignedIn: true, userId: action.payload };
    case SIGN_OUT:
      return { ...state, isSignedIn: false, userId: null };
    default:
      return state;
  }
};
```
* Example of a Redux Store : src/reducer/index.js
```
import { combineReducers } from 'redux';
import { reducer as formReducer } from 'redux-form';
import authReducer from './authReducer';
import streamReducer from './streamReducer';

export default combineReducers({
  auth: authReducer,
  form: formReducer,
  streams: streamReducer
});

```
## mapStateToProps - Grider 263
* Two arguments: ownProps and state
* ownProps refer to the props of the component
* state refers to the store
``
const mapStateToProps = (state, ownProps) => {
  return { stream: state.streams[ownProps.match.params.id] };
};
``


# Commonly encountered Errors when debugging
### Error: Actions must be plain objects. Use custom middleware for async actions (Grider 163)
1. The transpiler produces two possible return values. The first return value is a REQUEST object, not a Plain Object.
2. The Request process takes time to execute, a plain object containing type and payload is returned before the request is completed.
# Redux dev tools
* Install Redux Dev Tools Chrome Extension
* at index.js file
```
import { createStore, applyMiddleware, compose } from "redux";
const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
const store = createStore(
  reducers,
  composeEnhancers(applyMiddleware())
);
```
* Debug session
```
localhost:3000?debug_session=somerandomstring
```
# Concepts

**Store**
* Stores the state of React Components
* Receives an Action from the Action Creator
* Sends the action and associated current state to the Reducer 
* State is immutable (cannot be modified) - It is recreated by the reducer
* Only way to change the store is via an action from Action Creator

**Reducer**
* The reducer is a pure function that takes the previous state and an action, and returns the next state.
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
* Core idea: never mutate the state: the state cannot be changed (immutable). 
* With no ES6: Object.assign() is used to create a new copy of the state (New state is returned by the reducer)
* E.g.[Object.assign(target, ...sources)](https://appdividend.com/2018/12/27/javascript-object-assign-example-object-assign-tutorial/)
* E.g.in Redux: Object.assign({}, state, {visibilityFilter: action.filter})
* With ES6 the above equivalent is:  { ...state, visibilityFilter: action.filter } 
* Triple dot is the [Object spread operator](https://redux.js.org/recipes/using-object-spread-operator)

**Action Creator**
* Receives a state change request from React Component
* Dispatches an Action to the Store

**Thunk**
* Allows call to dispatch directly so that it can be used for async requests
* [make asynchronous calls in the “Redux way”.](https://blog.tylerbuchea.com/super-simple-redux-thunk-example/)
* At store.js
```
import { createStore, applyMiddleware, compose } from 'redux';
...
const store = createStore(
  rootReducer,
  initialState,
  applyMiddleware(thunk)
);
```
* At the itemActions.js (we perform the asynchronous process before submitting an ACTION to the REDUCER)
* Pass dispatch in as an argument, and use dispatch to create and Action
```
export const getRepos = username => async dispatch => {
  try {
    const url = `https://api.github.com/users/${username}/repos?sort=updated`;
    const response = await fetch(url)
    const responseBody = await response.json();
    dispatch(addRepos(responseBody));
  } catch (error) {
    console.error(error);
    dispatch(clearRepos());
  }
}
```
* Notice the applyMiddleware(thunk) call. This tells redux to accept and execute functions as return values. Redux usually only accepts objects like { type: 'ADD_THINGS', things: ['list', 'of', 'things'] }.
* Typical Redux with no Thunk
```
export const getItems = () => {
  return { type: GET_ITEMS };
};
export const deleteItem = id => {
  return { type: DELETE_ITEM, payload: id };
};
```
* But now that you've applied the Redux Thunk middleware you can return a function. 
* The middleware checks if the action return is an object our function if it's a function it will execute the function and inject a callback function called dispatch. This way you can start an asynchronous task and then use the dispatch callback to return a regular redux object action some time in the future. 
* Dispatch will call a function that sends an Action to the Reducer
```
export const addRepos = repos => ({
  type: 'ADD_REPOS',
  repos,
});

export const clearRepos = () => ({ 
  type: 'CLEAR_REPOS' 
});
```

**Combine Reducer**
* [Combine Reducers](https://redux.js.org/api/combinereducers) and how the state information in the application is organized
* Each component has a block of state: E.g. below, each has its own set of states: potato and tomato
```
rootReducer = combineReducers({potato: potatoReducer, tomato: tomatoReducer})
// This would produce the following state object
{
  potato: {
    // ... potatoes, and other state managed by the potatoReducer ...
  },
  tomato: {
    // ... tomatoes, and other state managed by the tomatoReducer, maybe some nice sauce? ...
  }
}
```

**Connect**
* The connect() function connects a React component to a Redux * store.
* It provides its connected component with the pieces of the data it needs from the store, and the functions it can use to dispatch actions to the store.
* It does not modify the component class passed to it; instead, it returns a new, connected component class that wraps the component you passed in.
* [Ref](https://react-redux.js.org/api/connect)

**Dispatch**
* dispatch is a function of the Redux store. You call store.dispatch to dispatch an action. This is the only way to trigger a state change.
* With React Redux, your components never access the store directly - connect does it for you. 
* By default, a connected component receives props.dispatch and can dispatch actions itself.
* Example: shopping_list.js
```
import { connect } from "react-redux";
import { getItems, deleteItem } from '../actions/itemActions';
import PropTypes from "prop-types";
class ShoppingList extends React.Component {
  static propTypes = {
    getItems: PropTypes.func.isRequired,
    item: PropTypes.object.isRequired
  };
  ...

}
// export default ShoppingList;
const mapStateToProps = state => ({
  item: state.item
});

export default connect(
  mapStateToProps,
  { getItems, deleteItem }
)(ShoppingList);
```
* [Ref](https://react-redux.js.org/6.x/using-react-redux/connect-mapdispatch#connect-dispatching-actions-with-mapdispatchtoprops)

***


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
## create store.js - BOILER PLATE (same folder as App.js)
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
export default connect(mapStateToProps, {fetchPosts})(Posts)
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
### Map the state in Redux into prop of the React Component: components/post.js
*** Note that prop = posts is declared in the Root Reducer**
*** Note that state = posts is declared in the Root Reducer**

```
const mapStateToProps = state => ({
  posts: state.posts.items
})
```
* Use the prop within components/post.js
```
this.props.posts.map(...)
```

## Adding [Prop-types](https://blog.logrocket.com/validating-react-component-props-with-prop-types-ef14b29963fc/)
### React Component: components/post.js

```
import PropTypes from 'prop-types'
...
Posts.propTypes={
fetchPosts: PropTypes.func.isRequired,
posts: PropTypes.array.isRequired
}
```
## Creating the second action

### Update file: actions/postActions.js (Example Action for NEW_POST)
```
export const createPosts = (postData) => dispatch => {
    fetch(https://jsonplaceholder.typicode.com.posts, {
        method: 'POST',
        headers: headers: { 'content-type':'application/json'},
        body: JSON.stringify(postData)
    })
    .then(res=>res.json())
    .then(post=>dispatch({
       type: NEW_POST,
       payload: post
    })
  );
}
```
### Update file: actions/postReducer.js (Example Action Reducer for NEW_POST)
```
export default function (state=initialState, action) {
  switch(action.type) {
    case FETCH_POSTS:
        return {
            ...state,
            items: action.payload
        }
    case NEW_POST:
        return {
            ...state,
            item: action.payload
        }
    default:
       return state;
  }
}
```
### Update file: components/postForms.js (Example React Component to trigger NEW_POST)
```
import {connect} from 'react-redux'
import PropTypes from 'prop-types'
import CreatePost from '../actions/postActions'
...

this.props.createPost(post)

...
export default connect(null, {createPost})(PostForm)

```
### Update file: components/posts.js (Example React Component to consume NEW_POST)
```
...
this.props.posts.unshift(nextProps.newPost)
...
PostForm.propTypes={
createPost: PropTypes.func.isRequired,
post: PropTypes.array.isRequired,
newPost: PropTypes.object
}
const mapStateToProps = state => ({
  posts: state.posts.items,
  newPost: state.posts.item
})

```

# Redux Example Project
[Redux Example Project](https://github.com/bradtraversy/mern_shopping_list)
## Install redux in the client folder
* npm install redux redux-thunk react-redux

***

# Reference - Traversy

* [Redux Crash Course](https://www.youtube.com/watch?v=93p3LxR9xfM) 
* Start at 22:00 mins


***


# Redux Quick Start - Boiler Plate - Grider

* npm install redux react-redux
* Create files: actions/index.js and reducers/index.js
* Update the src/index.js with following boilerplate format:
```
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore } from "redux";

import App from "./components/App";
import reducers from "./reducers";

const store = createStore(reducers);

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```
* Fill in the contents of reducers/index.js as below (Test code to confirm the setup has gone well):
```
import { combineReducers } from "redux";
export default combineReducers({ replaceMe: () => "Apple" });
```
* Confirm Boiler Plate install is successful - RUN THE APP - MAKE SURE NO ERRORS
* npm start
* Construct a list of actions creators with following formt
```
export const signIn = () => {
  return { type: "SIGN_IN" };
};
```
### Integrate action creators with the component
* Modify the component: e.g. GoogleAuth
```
import { connect } from "react-redux";
import { signIn, signOut } from "../actions";
// The code that triggers the actions below
  onAuthChange = isSignedIn => {
    if (isSignedIn) {
      this.props.signIn();
    } else {
      this.props.signOut();
    }
// Connect the actions using connect()
export default connect(
  null,
  { signIn, signOut }
)(GoogleAuth);
```
* Note: the first argument in the connect function is NULL
* The actions have been specified, but not yet the reducers

### Integrate reducers with the component
* Note: REDUCERS COMBINED => State of the Application
*
```
// Use the state isSignedIn as a Prop
  renderAuthButton() {
    if (this.props.isSignedIn === null) {
      return null;
    } else if (this.props.isSignedIn) {
      return (
        <button onClick={this.onSignOutClick} className="ui red google button">
          <i className="google icon" />
          Sign Out
        </button>
      );
    } else {
      return (
        <button onClick={this.onSignInClick} className="ui red google button">
          <i className="google icon" />
          Sign In with Google
        </button>
      );
    }
  }
// Map the state isSignedIn to props
const mapStateToProps = state => {
  return { isSignedIn: state.auth.isSignedIn };
};
// Map State to Props: The first Argument in connect()
export default connect(
  mapStateToProps,
  { signIn, signOut }
)(GoogleAuth);

```
### Define the reducers
```
// authreducer.js
const INTIAL_STATE = {
  isSignedIn: null
};

export default (state = INTIAL_STATE, action) => {
  switch (action.type) {
    case "SIGN_IN":
      return { ...state, isSignedIn: true };
    case "SIGN_OUT":
      return { ...state, isSignedIn: false };
    default:
      return state;
  }
};
```
```
// index.js
import { combineReducers } from "redux";
import authReducer from "./authreducer";
export default combineReducers({
  auth: authReducer
});
```
* Note: the reducer component "auth" is referred to in the GoogleAuth component in MapStateToProps
```
const mapStateToProps = state => {
  return { isSignedIn: state.auth.isSignedIn };
};
```

***

# Redux Form Handling
* Use this version: latest version has bugs
```
npm install redux-form@8.1.0
```
**Field Handling (Grider 231)**
* Use the Field component for connecting the form to every field
* Notice: component={this.renderInput}
```
  render() {
    return (
      <form className="ui form">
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
* renderInput
```
  renderInput({ input, label }) {
    return (
      <div className="field">
        <label>{label}</label>
        <input {...input} />
      </div>
    );
  }
```
**Form Handling (Grider 232)**
* Use a prop from redux-forms for connecting the event handler: this.props.handleSubmit
```
      <form
        onSubmit={this.props.handleSubmit(this.onSubmit)}
        className="ui form error"
      >
```
* onSubmit no longer required to handle the event.preventDefault() 
* Input props is not an "event" input props is a set of form related values. 
```
    onSubmit = formValues => {
      this.props.createStream(formValues);
    };
```
* Old way: onSubmit is handling an event object
* New way: onSubmit is handling the form values: i.e. title, description, etc

# Redux Thunk - middleware to help make requests in a redux application
### Blog demo App - Grider 156 (Part 14)
* create-react-app blog
* npm install redux react-redux axios redux-thunk
* remove all contents from src folder
* Boilerplate src/index.js
```
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore } from "redux";

import App from "./components/App";
import reducers from "./reducers";

ReactDOM.render(
  <Provider store={createStore(reducers)}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```
* Boilerplate: src/reducers/index.js
```
import { combineReducers } from "redux";
export default combineReducers({
  dummy: () => "This is a dummy reducer"
});
```
* Boilerplate: src/components/App.js
```
import React from "react";

const App = () => {
  return <div className="ui container">App</div>;
};

export default App;
```
* Boilerplate: src/actions/index.js
```
export const fetchPosts = () => {
  return {
    type: "FETCH_POSTS"
  };
};
```
* Semantic UI CDN
* https://cdnjs.com/libraries/semantic-ui
* https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.4.1/semantic.min.css
### Grider 159 - Fetching Data from an API
* The flow: 
1. ComponentDidMount calls an Action Creator
2. Action Creator makes an API request
3. API responds with Data
4. Action Creator calls an action with the data as payload
5. A reducer sees the action, and updates the state
6. The component rerenders because the state has been updated.
* Notes:
1. ComponentDidMount makes a Call to the API using the ACTION CREATOR
2. ACTION CREATOR is responsible for making an API Request
3. MapStateToProps - when state changes, the component will re-render
### Grider 160 - Connecting the Action Creator
* PostList.js: import {connect}, import {actionCreators}, insert connect() to export default statement
```
import React from "react";
import {connect} from 'react-redux'
import {fetchPosts} from '../actions'
class PostList extends React.Component {
  componentDidMount() {
    this.props.fetchPosts();
  }
  render() {
    return <div>PostList</div>;
  }
}
export default connect(null, {fetchPosts:fetchPosts})(PostList);

```
