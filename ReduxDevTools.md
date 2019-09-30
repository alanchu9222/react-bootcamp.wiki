# Check the State of the App Using Redux Dev Tools
```
import { combineReducers } from "redux";
import { reducer as formReducer } from "redux-form";
import authReducer from "./authReducer";
import streamReducer from "./streamReducer";

export default combineReducers({
  auth: authReducer,
  form: formReducer,
  streams: streamReducer
});

```
* ![React Dev Tool](https://github.com/alanchu9222/react-bootcamp/blob/master/reduxdevtool.png?raw=true)