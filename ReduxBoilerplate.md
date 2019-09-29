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