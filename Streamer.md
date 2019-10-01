# Starting point
```
create-react-app project
cd project
delete everything in the src folder
create components folder
create index.js file
create app.js in the components folder
```
* npm install redux
* npm install react-redux
* npm start to execute and automatically reload when files are updated
```
import React from "react";
import ReactDOM from "react-dom";
import App from "./components/App";
ReactDOM.render(<App />, document.querySelector("#root"));
```
# 13 - Integrate React and Redux
**141 - Design of a Redux App**
* Function components vs Class based components: With Redux state management, no longer need class based components to manage state, we can use Function based components instead.
* Design process
* Identify the reducers: functions that handle individual states in the applications
* E.g. Song list reducer, Selected song reducer
* Identify the Action Creators (to change the state):
* E.g. Select song (An action -> will trigger a reducer to change a state)
* E.g. App components: App, Song List, Song Detail
*
**142 - How Redux App Works**
* **Redux Store** = all the Reducers combined - contains the state for the application
* **Provider**- accepts the store as a Prop. The APP is inside the provider. It provides information to ALL the components in the App.
* **Connect**- an instance is created for any component that needs to talk to the provider. Connect is a Wrapper for the Component.
* Context System - Allows any child to connect with any parent without passing through intermediate components. This is used by CONNECT to link the component to the PROVIDER. This allows the COMPONENT to read the contents of the STORE.
* Connect - passes the Action Creators to the COMPONENT as a Prop (E.g. Select Song)
* Connect - passes the State information to the COMPONENT as a Prop (E.g. Song List)
*
**143 - Redux App Project Structure**
```
/src/index.js
/src/components/*
/src/actions/*
/src/reducers/*
```
**144 - Create actions index.js file**
* what is the action we want to create? E.g. Select Song
* /actions/index.js
```
// Action Creator
const selectSong=(song)=>{
    return {
        type: "SONG_SELECTED",
        payload: song
    }
}
```
**144 - Create reducers index.js file**
* The reducer handles the static data e.g. song list
* The reducer handles the getting data from the store e.g. what is the selected song?
```
const songReducer = () => {
  return [
    { title: "Macarena", duration: "3:00" },
    { title: "We are the world", duration: "3:18" },
    { title: "Dilemma", duration: "4:00" },
    { title: "Careless Whisper", duration: "3:20" },
    { title: "All Star", duration: "3:15" }
  ];
};
const selectedSongReducer = (selectedSong = null, action) => {
  if (action.type === "SONG_SELECTED") {
    return action.payload;
  }
  return selectedSong;
};
```
**145, 146 - Set up the Provider**
* Setup Provider: combineReducer in the src/reducer/index.js
```
import { combineReducers } from "redux";

export default combineReducers({
  songs: songsReducer,
  selectedSong: selectedSongReducer
});
```
* Setup the Provider: src/index.js
* Goal: Get Provider to the top of the Component Heirarchy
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
**147, 148 - Connect Function**
* Create a component that is wrapped by { connect } 
* Map the State from the store to the Props in the component
```
import React from "react";
import { connect } from "react-redux";
class SongList extends React.Component {
  render() {
    return <div>SongList</div>;
  }
}
const mapStateToProps = state => {
  return { songs: state.songs };
};
export default connect(mapStateToProps)(SongList);
```
**150, 151 - Connect Action Creators**
* Action Creator is passed into the component as a Prop by Connect
* The Action Creator is the event hander for a click event
```
import { connect } from "react-redux";
import { selectSong } from "../actions";

class SongList extends React.Component {
  renderList() {
    return this.props.songs.map(song => {
      return (
            <button
              className="ui button primary"
              onClick={() => this.props.selectSong(song)}
            >
              Select
            </button>
      );
    });
  }
  render() {
    return <div>{this.renderList()}</div>;
  }
}
const mapStateToProps = state => {
  return { songs: state.songs };
};
export default connect(
  mapStateToProps,
  {
    selectSong
  }
)(SongList);
```
### The Connect wrapper function
* First argument: list of all the props
* Second argument: list of action creators: when called, they are passed to the "STORE DISPATCHER" to trigger the appropriate reducer function to cause an ACTION. E.g. selectedSongReducer (scroll up and see above)
```
export default connect(
  mapStateToProps,
  {
    selectSong
  }
)(SongList);
```


# 14 - Async Actions with Redux Thunk
# 15 - Redux Store Design
# 16 - React Router
# 17 - Authentication with React
# 18 - Redux Dev Tools
# 19 - Redux Forms
# 20 - REST based React App
### 340 - Asynchronous Actions with Redux Thunk
* Setup json-server (refer Grider-339)
* npm install axios redux-thunk

# 21 - React Portal
### 274 Creating a portal/modal 
* index.html
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.4.1/semantic.min.css"
    />
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>
    <div id="modal"></div>
  </body>
</html>
```
* Modal.js
* Notice the event handler to route the application back to main page if user clicks on the background or anywhere on the screen
*     <div onClick={props.onDismiss} className="ui dimmer modals visible active">
```
import React from "react";
import ReactDOM from "react-dom";
const Modal = props => {
  return ReactDOM.createPortal(
    <div onClick={props.onDismiss} className="ui dimmer modals visible active">
      <div
        onClick={e => e.stopPropagation()}
        className="ui standard modal visible active"
      >
        <div className="header">{props.title}</div>
        <div className="content">{props.content}</div>
        <div className="actions">{props.actions}</div>
      </div>
    </div>,
    document.querySelector("#modal")
  );
};
export default Modal;
```
* Usage example in StreamDelete.js
```
import Modal from '../Modal';
class StreamDelete extends React.Component {
...
...
  render() {
    return (
      <Modal
        title="Delete Stream"
        content={this.renderContent()}
        actions={this.renderActions()}
        onDismiss={() => history.push('/')}
      />
    );
  }
}


```
* Note: When the user clicks on a button described inside "renderActions", application is routed back to main page (dismissing the modal screen)
* However if the user clicks on the modal outside of the button. The panel is dismissed and routed back to the main screen. We want to keep the panel active if the user clicks outside of the buttons but on the panel.
* The code below is required to stop propagation of the event to the parent
```
onClick={e => e.stopPropagation()}
```
* The React code fragment describing the Button handling is shown below. Grider 277
```
 renderActions() {
    const { id } = this.props.match.params;

    return (
      <React.Fragment>
        <button
          onClick={() => this.props.deleteStream(id)}
          className="ui button negative"
        >
          Delete
        </button>
        <Link to="/" className="ui button">
          Cancel
        </Link>
      </React.Fragment>
    );
  }

```
* A react Fragment (Grider 277) is a way to encapsulate the functionality of the DOM fragment without using an additional DIV container

![react-fragment](https://raw.githubusercontent.com/alanchu9222/react-bootcamp/master/ReactFragment.png)
### React Fragment can be represented with the following shorthand <></>

# 22 - Implementing Streaming Video

