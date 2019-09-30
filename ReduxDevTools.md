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

## Event Flow - Create Stream
* **StreamCreate Component**: The Create Stream form is presented to the user 
* User Enters details and the information is stored into the Form:"streamCreate" 
* User Submits the form, the action creator: createStream is triggered
* The **createStream action Creator**: makes a POST request to the server via (Async/Await)
* A Response is received from the server.
* The Response is dispatched to the Reducer
* **Reducer**: The state of the Stream component is updated with one additional Stream Object.
