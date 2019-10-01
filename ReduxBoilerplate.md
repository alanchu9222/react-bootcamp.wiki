## Redux Thunk - middleware to help make requests in a redux application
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
* Boilderplate: src/actions/index.js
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

# Redux and Restful Conventions

| Action           | Method | Route        | Response         |
|------------------|--------|--------------|------------------|
| List all Records | GET    | /streams     | Array of Records |
| Get One Record   | GET    | /streams/:id | Single Record    |
| Create Record    | POST   | /streams     | Single Record    |
| Update Record    | PUT    | /streams/:id | Single Record    |
| Delete Record    | DELETE | /streams/:id | Nothing          |

## Resources
* [jsonplaceholder](http://jsonplaceholder.typicode.com/)
* [jsonserver](http://jsonplaceholder.typicode.com/)
### JSON Server Setup - Grider 239
* Create a folder api
* npm install json-server
* create a file src/api/db.json
```
{
  "streams": []
}
```
* Update the package.json
```
{
  "name": "api",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "json-server -p 3001 -w db.json"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "json-server": "^0.15.1"
  }
}
```
* npm start
* The server is now running at port 3001
### Create a Record Redux/REST - Grider 240-242 - Action Creator Setup
* npm install axios redux-thunk
* Create the file containing api 
* Example: src/apis/streams.js
```
import axios from "axios";

export default axios.create({
  baseURL: "http://localhost:3001"
});
```
* At the Create Record Component. E.g. components/streams/StreamCreate.js 
```
import streams from "../apis/streams";
import { connect } from "react-redux";
import { createStream } from "../../actions";
  onSubmit = formValues => {
    this.props.onSubmit(formValues);
  };

const formWrapped = reduxForm({
  form: "streamCreate",
  validate
})(StreamCreate);

export default connect(null, {createStream})(formWrapped);
```
* Note: **createStream** is the Action Creator called on submit of the form
* Note: connect() the first argument is mapStateToProps, the second argument is a list of Action Creators
* At the Action Creators. E.g. /src/actions/index.js
```
import { CREATE_STREAM } from "./types";
import streams from "../apis/streams";
export const createStream = formValues => async dispatch => {
  streams.post("/streams", formValues);
  dispatch({ type: CREATE_STREAM, payload: response });
};
``` 
* Ensure that the src/index.js has Middleware capability all set up
1. import { createStore, applyMiddleware, compose } from "redux";
2. const store = createStore(reducers, composeEnhancers(applyMiddleware(reduxThunk)));
3. import reduxThunk from "redux-thunk";

```
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore, applyMiddleware, compose } from "redux";
import reduxThunk from "redux-thunk";

import App from "./components/App";
import reducers from "./reducers";

const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
const store = createStore(
  reducers,
  composeEnhancers(applyMiddleware(reduxThunk))
);

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```
* Test: chrome-dev-tools
* Look at the network panel: filter for XHR requests 
* Test: db.json
* Look at the db.json file contents: confirm that new record has been added

### Bulk Action Creators Redux/REST - Grider 243
```
export const createStream = formValues => async dispatch => {
  const response = await streams.post("/streams", formValues);
  dispatch({ type: CREATE_STREAM, payload: response.data });
};

export const fetchStreams = formValues => async dispatch => {
  const response = await streams.get("/streams");
  dispatch({ type: FETCH_STREAMS, payload: response.data });
};

export const fetchStreams = () => async dispatch => {
  const response = await streams.get("/streams", formValues);
  dispatch({ type: FETCH_STREAMS, payload: response.data });
};

export const fetchStream = id => async dispatch => {
  const response = await streams.get(`/streams/${id}`);
  dispatch({ type: FETCH_STREAM, payload: response.data });
};

export const editStream = (id,formValues) => async dispatch => {
  const response = await streams.put(`/streams/${id}`, formValues);
  dispatch({ type: EDIT_STREAM, payload: response.data });
};

export const deleteStream = id => async dispatch => {
  await streams.delete(`/streams/${id}`);
  dispatch({ type: DELETE_STREAM, payload: id });
};
```
### Additional considerations for Action Creators (Grider 271)
* history component is used to route the application back to main page
* For a put request, patch is used instead. The put request will overwrite existing data with new data. While the patch request will modify the specified fields, while maintaining existing content
```
export const editStream = (id, formValues) => async dispatch => {
  const response = await streams.patch(`/streams/${id}`, formValues);
  dispatch({ type: EDIT_STREAM, payload: response.data });
  history.push("/");
};
```
* [Details on React Router DOM/history](https://github.com/alanchu9222/react-bootcamp/wiki/ReactRouterDom) 