# Porting Travel Guide to Redux in 7 steps

* Reference Grider 14 - Blog

### Step 1: Replace index.js with redux boilerplate
```
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore, applyMiddleware } from "redux";
import thunk from "redux-thunk";

import App from "./components/App";
import reducers from "./reducers";

const store = createStore(reducers, applyMiddleware(thunk));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.querySelector("#root")
);

```
### Step 2: Install packages
* npm install redux react-redux redux-thunk axios

### Step 3: Reducer place holder boiler plate
```
Create folder: reducers
Create file: index.js
import { combineReducers } from "redux";
export default combineReducers({
  dummy: () => "This is a dummy reducer"
});

```
### Step 4: Setup action creators
```
Create folder: actions
Create file: index.js

An Asynchronous Action Creator Example


import jsonPlaceholder from "../apis/jsonPlaceholder";
export const fetchPosts = () => async dispatch => {
  const response = await jsonPlaceholder.get("/posts");
  dispatch({ type: "FETCH_POSTS", payload: response });
};

A Synchronous Action Creator Example

export const fetchPosts = () => {
  const response = “Hello World!”;
  return { type: "FETCH_POSTS", payload: response };

```
### Step 5: Call an action from the react component
```
import React from "react";
import { connect } from "react-redux";
import { fetchPosts } from "../actions";
class PostList extends React.Component {
  componentDidMount() {
    this.props.fetchPosts();
  }
  render() {
    return <div>PostList</div>;
  }
}
export default connect(
  null,
  { fetchPosts: fetchPosts }
)(PostList);

```
### Step 6: Organise APIs into separate folder
* Create folder apis
* Create file for the api: (Example)
```
import axios from "axios";
export default axios.create({
  baseURL: "https://jsonplaceholder.typeicode.com"
});

```
### Step 7: Update the reducers
* Rules for reducers (Grider 167)
1.	Must return a value
2.	Produces state data based on previous state data & an action
3.	Has no dependency on external functions
4.	Must not mutate the input state – Reason: a new return state is detected and triggers the react application to re-render. If original state is modified, and no new state is returned, React will not re-render.

* Index.js
```
import { combineReducers } from "redux";
import postsReducer from ".postsReducer";
export default combineReducers({
  posts: postsReducer
});

postsReducer.js
export default (state = [], action) => {
switch (action.type) {
    case “FETCH_POSTS”
        return action.payload;
         break;
    default:
       return state;
   } 
};
```
### Step 8: MapStateToProps
```
import React from "react";
import { connect } from "react-redux";
import { fetchPosts } from "../actions";
class PostList extends React.Component {
  componentDidMount() {
    this.props.fetchPosts();
  }
  render() {
    return <div>PostList</div>;
  }
}
Const mapStateToProps = (state) => {
    Return {posts:state.posts};
}
export default connect(
  mapStateToProps,
  { fetchPosts: fetchPosts }
)(PostList);

```