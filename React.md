# Conventions
### Capital letters
* Used for Component names: e.g. Provider
* library names are lower case: e.g. 'react-redux';
### Curly Braces
* Named export vs default exports: named exports are imported with curly braces
```
import { Provider } from 'react-redux';
``` 
###
###
### Local Private Variables - can be used
* Not necessary to declare type var or const or let 
* Not necessary to be state or a prop
* The private variable scope is valid component wide
* Example: this.auth is declared on first use. and is neither a component state variable nor a prop.
* The private variable is available component wide
```
class GoogleAuth extends React.Component {
  componentDidMount() {
    window.gapi.load("client:auth2", () => {
      window.gapi.client
        .init({
          clientId:
            "720958182445-5c4rlda25ekg8ep4m0d1qstpr6qnnmdu.apps.googleusercontent.com",
          scope: "email"
        })
        .then(() => {
          this.auth = window.gapi.auth2.getAuthInstance();
          this.auth.isSignedIn.listen(this.onAuthChange);
        });
    });
  }
```
* Example usage elsewhere in the same component
```
  onSignInClick = () => {
    this.auth.signIn();
  };

  onSignOutClick = () => {
    this.auth.signOut();
  };
```
# Concepts
### What is a Reducer
* The reason why a redux reducer is called a reducer is because you could "reduce" a collection of actions and an initial state (of the store) on which to perform these actions to get the resulting final state . ... The reducer is a pure function that takes the current state and an action, and returns the next state.
### Default vs Named Exports
* Default export : exports one function 
```
// some component description
export default App 
```
* Named export : exports multiple function 
```
const selectSong=(song)=>{
    return {
        type: "SONG_SELECTED",
        payload: song
    }
}
```
* When importing named export, use curly braces
* When importing default export, don't use curly braces
### Server Side vs Client Side Rendering
* [SSR vs CSR](https://www.freecodecamp.org/news/server-side-rendering-your-react-app-in-three-simple-steps-7a82b95db82e/)

### [Hooks](https://reactjs.org/docs/hooks-intro.html)

# Workflows
### Set up redux application
1. Create folder structure with subfolders: components, reducers, actions
2. Create actions/index.js
3. Create reducers/index.js
4. Import Provider into index.js. Import createStore from 'redux'
5. import reducers



# State Management with Redux
* Function components vs Class based components: With Redux state management, no longer need class based components, Use Function based components instead.
* Design process
* Identify the reducers: functions that handle individual states in the applications
* E.g. Song list reducer, Selected song reducer
* Identify the Action Creators (to change the state):
* E.g. Select song (An action -> will trigger a reducer to change a state)
* E.g. App components: App, Song List, Song Detail

**Running an application**

* [Hooks](https://reactjs.org/docs/hooks-intro.html)
* [Hooks](https://reactjs.org/docs/hooks-intro.html)

**Components**
* [DatePicker](https://reactjs.org/docs/hooks-intro.html)
* [Auto suggest](https://github.com/moroshko/react-autosuggest)

**Tricky problems**
* [Change in state array does not trigger UI change](https://stackoverflow.com/questions/40686956/change-element-in-state-array-does-not-trigger-ui-change)
* [How does fetch differ from axios](https://github.com/axios/axios/issues/314)
## Patterns
* Using Redux Connect with Functions
* Example of map state to props 
* Props accessed directly: instead of "this.props" prefix "props" prefix is used.
* In this example: song is passed into SongDetail as {song}
* [Destructuring for Functions](https://dev.to/arnas/destructuring-react-props-for-the-cleaner-code-293)
* { song } == props.song
```
import React from 'react';
import { connect } from 'react-redux';

const SongDetail = ({ song }) => {
  if (!song) {
    return <div>Select a song</div>;
  }

  return (
    <div>
      <h3>Details for:</h3>
      <p>
        Title: {song.title}
        <br />
        Duration: {song.duration}
      </p>
    </div>
  );
};

const mapStateToProps = state => {
  return { song: state.selectedSong };
};

export default connect(mapStateToProps)(SongDetail);
```

## Standard Workflow
* create-react-app to-do-list
* Install packages required
* Modify app.js
* Import packages : import React from "react";

## Execute the Application
* npm start (this will launch browser at localhost:3000) 
* Note: the app will automatically update when the file is saved next time 

# React Router
* npm install react-router-dom
* Components used: BrowserRouter, Route, Link
```
const App = () => {
  return (
    <div>
      <BrowserRouter>
        <div>
          <Route path="/" exact component={Page1}></Route>
          <Route path="/page2" component={Page2}></Route>
        </div>
      </BrowserRouter>
    </div>
  );
};
```
* To link to the routes use: <Link>
```
<Link to="/"> Navigate to Page One </Link>
```

# React Authentication (OAUTH 2.0)
* Oauth Authentication: Google, Facebook, Linkedin, Github
* gapi.auth2.getAuthInstance().signIn
* gapi.auth2.getAuthInstance().signOut
* gapi.auth2.getAuthInstance().isSignedIn.get()
* gapi.auth2.getAuthInstance().isSignedIn.listen()
* gapi.auth2.getAuthInstance().currentUser.get().getId();

### Functions within a GoogleAuth Component
* ComponentDidMount(): Load GoogleAPI and create an instance of auth (use the client id provided)
* hook up event listener to check if signed in : onAuthChanged
* Offer option to sign in if currently signed out: Provide the button with auth.signin()
* Offer option to sign out if currently signed in: Provide the button with auth.signout()

# Redux Quick Start - Boiler Plate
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
# Redux Form Handling

# CRUD with React Redux
# CRUD Application Error Handling 

# Error when running create-react-app
* Delete files in C:\Users\alan\AppData\Roaming\npm-cache