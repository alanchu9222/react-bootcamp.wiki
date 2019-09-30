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
* ![Redux Dev Tool](https://github.com/alanchu9222/react-bootcamp/reduxdevtool.png)
