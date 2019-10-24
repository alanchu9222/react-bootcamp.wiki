### Lifecycle methods
* We can trigger componentDidUpdate with a prop by assigning the prop to a Key attribute in a render component
```
  render() {
    /* Only do this when showing the video */
    if (this.props.isVideoMode) {
      document.querySelector(".login").setAttribute("class", "hideLogin");
    } else {
      document.querySelector(".login").removeAttribute("class", "hideLogin");
    }

    return <div key={this.props.isVideoMode}>{this.renderAuthButton()}</div>;
  }
```
* Some rules on how React Router affects the lifecycle hooks
* [React Router - Lifecycle Methods](https://github.com/ReactTraining/react-router/blob/1.0.x/docs/guides/advanced/ComponentLifecycle.md)
## What is React
* It is an open source **library** that is used to create UI components using **declarative code**
* It is not a framework
* Declarative programming is often defined as any style of programming that is not imperative. A number of other common definitions attempt to define it by simply contrasting it with imperative programming. 
* Imperative: HOW. Declarative: WHAT
```
For example:
A high-level program that describes what a computation should perform.
Any programming language that lacks side effects 
(or more specifically, is referentially transparent)
A language with a clear correspondence to mathematical logic.[4]
```
## What is Unidirectional data flow
* [One direction data bindinf](https://medium.com/@lizdenhup/understanding-unidirectional-data-flow-in-react-3e3524c09d8e)
* Unidirectional flow makes it easier to debug
* In React: a parent passes data to the child using props.
* A child passes information back top parent via a callback contained in the prop.

## this.props.children
* Refers to the content encapsulated by the component tag when it is being used
* <MyComponent>This is the content</MyComponent>
* The content is accessed in the component definition as this.props

## User defined methods in a ES6 class are not automatically bound.
* The method in the class must be bound to the class scope explicitly in the class constructor.

```
class example extends React.component {
   constructor(props) {
      super(props);
      this.myMethod = this.myMethod.bind(this);
   }
   myMethod = function(arg1) {
      // Do stuff
   }
}
```

 
## The Meaning of Super
* [What is the meaning of Super](https://stackoverflow.com/questions/40433463/what-does-calling-super-in-a-react-constructor-do)
1. Super can only be called in the constructor
2. Super is used to initialise THIS in the component
3. Super(Props) must be called in order for PROPS to become available
* [Extra super](https://stackoverflow.com/questions/40433463/what-does-calling-super-in-a-react-constructor-do/404403224.)
4. Super is not required for using this.props if there is no constructor.
## Why do we need a constructor for React Class
* We do not need one if we are not (1) Initializing State (2) Binding Methods
* [Why do we need constructor](https://stackoverflow.com/questions/53022332/when-is-it-appropriate-to-use-a-constructor-in-react)

## Use Html5 Dataset property - to pass custom data to onCLick event handler
* Html5 - dataset property - is the capability of passing custom data into an event handler
* [html DOMstringmap](https://tfrommen.de/using-html5-data-attributes/) 
* Example: The render() function of a component uses {showButton(button-parameter)} where the button is rendered with any value on custom-parameter, this value is passed onto the event handler so that handling is custmised to the button-parameter
* Note: the setup happens at "data-time" where time is the paramater
* Note: the parameter value is retrieved by the click handler at e.currentTarget.dataset.time
```
  handleTimeClick = e => {
    console.log("The time selected is " + e.currentTarget.dataset.time);
  };
  showButton = time => {
    // Data-time store the parameter for the onCLick Call
    // The value is retrieved using event.currentTarget.dataset.time
    return (
      <button
        style={{ width: "4rem" }}
        data-time={time}
        onClick={this.handleTimeClick}
      >
        {time}
      </button>
    );
  };

```
* Example Usage in Salsa Application
```
              <div>
                {this.showButton(time1)}
              </div>
```

## Webpack - Pitfalls - Loading an image from a local folder
* Must specify the "require" in order to use local filesystem
```
      <img src={require("./salsa.jpg")} width="50px" alt="" />
```
## State Management - Temporal Pitfalls
* Sometimes - the state does not exist yet... they exist after the the component is properly initialised
* Use the && operator to conditionally render a variable only when the information becomes avalable
```
this.state && this.state.playtime
```
* This is a useful approach. Sometimes the ternary operator is similarly useful
```
condition?(case true): (case false)
```

## Event Listeners in React
* Instead of adding an event listener the old way
```
   document.getElementById("myVideo").addEventListener(
       "loadedmetadata",
       function() {
         this.currentTime = 10;
       },
       false
     );
```
* Specify the events when the component is rendered
```
        <video
          id="myVideo"
          onLoadedMetadata={this.setupVideo2}
          controls
        >
```
* Instead of using the ID to reference the component instance, use REF
```
  constructor(props) {
    super(props);
    this.videoRef = React.createRef();
  }
render() {

return(<div>
        <video
          ref={this.videoRef}
          onLoadedMetadata={this.setupVideo2}
          height="380"
          controls
        >)
```
* When accessing the properties in the DOM - remember to precede the property name with "CURRENT"
```
  setupVideo2 = () => {
    this.videoRef.current.currentTime = 20;
  };

```
## UI Design Conventions
* Turn Off AutoComplete on Form Input
```
         <input {...input} autoComplete="off" />
```
* 
## What is a Prop?
* Example: this is a Field component being used in a React App
```
<form>
    <Field name="title" component={this.renderInput} label="Enter Title" />
</form>
```
* Within the renderInput Component, the props are:
```
{...formProps}, label
```
* formProps include ...input and meta
* where ...input = onChange and value
## React State Management
### Form Input Elements - Without Redux
* The component holds the real state of the object not the DOM
* The value of the form element: is set by a value contained in component state
* On change of an input value, the component state is updated to reflect the change
### Form Input Elements - With Redux-Forms
* The Store holds the state of the component
* On change of a form input: an action creator is called
* The value of the form input is determined by the value in the Store
* To handle forms specifically: Redux FOrms provides two services
1. ReduxForm MapStateToProps
2. ReduxForm Action Creator

## Redux Form Validation
* A redux form has a the following features
1. Each input is connected via a "Field" component
```
        <Field name="title" component={this.renderInput} label="Enter Title" />
```
2. The submit handler passes through the handleSubmit prop from redux form
```
      <form
        onSubmit={this.props.handleSubmit(this.onSubmit)}
        className="ui form error"
      >
```
3. Form validation is handled by a middleware function: normally called "validate"
```
const validate = formValues => {
    const errors = {};
  
    if (!formValues.title) {
      errors.title = 'You must enter a title';
    }
  
    if (!formValues.description) {
      errors.description = 'You must enter a description';
    }
  
    return errors;
  };
export default reduxForm({
  form: "streamCreate", 
  validate
})(StreamCreate);
```
4. The component does not need to handle event objects, only "formValues" maintained by redux-forms
5. Instead of connect() helper function. the reduxForm helper function is used.
## Redux Form Error Handling
1. The redux-form Field is connected to the component that renders the input element via form-props that contain "meta" field
```
         <Field name="title" component={this.renderInput} label="Enter Title" />
```
* Notice: component={this.renderInput}
```
  render() {
    return (
      <form
        onSubmit={this.props.handleSubmit(this.onSubmit)}
        className="ui form error"
      >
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
2. The "meta" property contains "error" message for the field that is populated during validation process.
* The error is displayed together with the input element
```
  renderInput = ({ input, label, meta }) => {
    const className = `field ${meta.error && meta.touched ? "error" : ""}`;
    return (
      <div className={className}>
        <label>{label}</label>
        <input {...input} autoComplete="off" />
        {this.renderError(meta)}
      </div>
    );
  };
```
3. The error message is conditionally rendered. depending on the "meta.touched" state.
* touch is true when the input element is inFocus and false when not inFocus
```
  renderError({ error, touched }) {
    if (touched && error) {
      return (
        <div className="ui error message">
          <div className="header">{error}</div>
        </div>
      );
    }
  }

```
# Conventions
### Capital letters
* Used for Component names: e.g. Provider, Field
* Function names are lower case: e.g. connect, reduxForm;
* Example
```
import {Field, reduxForm} from 'redux-form';
```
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

# CRUD with React Redux
# CRUD Application Error Handling 

# Error when running create-react-app
* Delete files in C:\Users\alan\AppData\Roaming\npm-cache