## Important reminder
* To setup a fresh repo checkout: run npm install
* To copy the connection string: make sure the name of the collection is correct
* Example - The default string selects the collection "test" when the correct collection is "shopping_list"  
## Launching the app
* server: npm run server
* client: npm start
* Update the server package.json to run concurrently: npm run dev
```
  "scripts": {
    "client-install":"npm install --prefix client",
    "start": "node server.js",
    "server": "nodemon server.js",
    "client": "npm start --prefix client",
    "dev": "concurrently \"npm run server\" \"npm run client\""
  },
``` 
## Reusable express template (Back End)
* Create a project folder
1.	Create a folder MERN_SHOPPING_LIST
*	npm init
*	main: server.js
*	license: MIT license
*	author: Alan Chu
2.	npm i express mongoose body-parser concurrently
3.	npm i -D nodemon
* [npm install -D](https://devdocs.io/npm/cli/install) 
*  This means that nodemon is not included in the production build (i.e. during deployment)

4.	Edit package.json
*	Scripts:
*	“start”: “node server.js”
*  Remove the test script

5.	Create server.js [Reference](https://github.com/alanchu9222/react-bootcamp/wiki/Express)
*	const express = require("express");
*	const mongoose = require("mongoose");
*	const bodyParser = require("body-parser");
*       const items = require("./routes/api/items");
*	const App = express();
*	// Body parser middleware
*	App.use(bodyParser.json());
* Notice: **process.env.PORT** is required for Heroku/deployment scenario
* const port=process.env.PORT || 5000
* App.listen(port, ()=>console.log(`Server started on port ${port}`))

6.	Create account with mlab/mongoDB atlas
7.	Login: Clusters:Collections:Add Database
*	Database: mern_shopping
*	Collection: mern_shopping
8.	Find the Connection string: MongoDB Atlas
*	**Clusters: Connect: Connect Your Application**
*	**Connection string is provided in the pop-up screen**
* FILL IN THE <**username**> <**password**> <**database_name**>
* Example: database_name = mern_shopping
* mongodb+srv://<**username**>:<**password**>@cluster0-vgrym.mongodb.net/**<database_name>**?retryWrites=true&w=majority
* [Setting up GOORM IDE with Atlas DB](https://www.youtube.com/watch?v=iJtOoeM_fS8&t=973s) - connection string is mentioned at 12:00 mins
9. keys.js
```
module.exports = {
  mongoURI: 'mongodb+srv://<username>:<password>@cluster0-vgrym.mongodb.net/test?retryWrites=true&w=majority' 
}
```
10. Create model file - Build the API for the Client to talk to the server  
* Use Capital to name the Models 
* Use all lowercase to name the project folders 
```
const mongoose = require("mongoose");
const Schema = mongoose.Schema;
const ItemSchema = new Schema({
  name: {
    type: String,
    required: true
  },
  date: {
    type: Date,
    default: Date.now
  }
});

module.exports = Item = mongoose.model("item", ItemSchema);
```
* Notice the parameters useNewUrlParser, useUnifiedTopology: required in the latest mongoDB version
.connect(db,**{ useNewUrlParser: true,  useUnifiedTopology: true  }**)

```
// Connect to Mongo
mongoose
.connect(db,{ useNewUrlParser: true,  useUnifiedTopology: true  })
.then(()=>{console.log("mongo db connected")})
.catch(err=>console.log(err))
```
11. Create routes/api/items.js for handling the API  - Build the API for the Client to talk to the server  
* routes file - use lowercase
* items.js [Reference](https://github.com/alanchu9222/react-bootcamp/wiki/Express)
* Notice that in a MERN full stack app: the App.js is now called "server.js"
```
const routes = require('./routes/api/items')
...
// Use routes
App.use('/api/items', items)
```
* Notice that the route specified in routes/api/items.js - assumes it is preceded with /api/items
```
router.get('/', (req,res) => {
    Item.find()
    .sort({date:-1})
    .then(items=>res.json(items))
})
```
### Testing
* npm run server
* expected result: mongo db connected
## Front End
* Create client subfolder
```
npm i -g create-react-app (only for the first time)
cd client
create-react-app .
```
* Add proxy to the package.json for the client: this means that the routes specified in the react app will all reference the proxy as a common baseline url
```
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "proxy":"http://localhost:5000",
```
* Delete react code: delete contents of App.css: remove index.css from index.js
* Remove the contents of className="App"
* Remove files: logo.svg, index.css

### Example of how Proxy is used in the React Application

* itemActions.js - Example below: the function called by react component to update the state of items in the shopping list. The path is referenced to the proxy specified in package.json.
```
export const getItems = () => dispatch => {
  dispatch(setItemsLoading());
  axios
    .get('/api/items')
    .then(res =>
      dispatch({
        type: GET_ITEMS,
        payload: res.data
      })
    )
    .catch(err =>
      dispatch(returnErrors(err.response.data, err.response.status))
    );
};
```
* Example of App.js - call to the Action
```
  componentDidMount() {
    this.props.getItems();
  }
```

## Build components for Front End
* npm install bootstrap reactstrap uuid react-transition-group
* Build AppNavBar and include in top level App component
* Build ShoppingList Component

## Add Redux To The Front End
* At the client folder: npm install i redux react-redux redux-thunk
* Note: redux-thunk: a different way to dispatch actions to the reducer when making async calls to the server
### Create store.js at the root client folder. (Boilerplate)
* Note: applyMiddleware is for thunk. An array called middleWare is created to store all middlewares used (e.g. thunk)
* Note: createStore had three input arguments: root reducer, initial state, the middleware
### Import provider: App.js (Refer Boilerplate)
* import provider from react-redux
* import store 
* Insert <Provider store={store}></Provider>

### Create reducers folder (refer Boilerplate) 
* index.js - contains combineReducer 
* itemReducer.js - the state is contained here - all the actions are listed here.
### Create actions folder (refer Boilerplate)
* types.js
* itemActions.js
### Quick integration check (trigger from React Component: ShoppingList.js)
```
import { connect } from 'react-redux';
import { getItems, deleteItem } from '../actions/itemActions';
...
// export default ShoppingList;
const mapStateToProps = state => ({
  item: state.item,
});
export default connect(
  mapStateToProps, { getItems }
)(ShoppingList);
```
* **Note: when an action is brought in from Redux: it is treated as a prop in the component**
* Note: the component no longer has a state object: it now relies on Redux to hold the state. 
* Note: A state in redux store is now mapped to a prop in the component: e.g. this.prop.item = state.item
* Example: This component now has the props mapped to Redux: getItem() from Redux and item (mapped from Redux)
```
  componentDidMount() {
    this.props.getItems();
  } 
```
### Connect React Component to Redux - pattern
* import { connect } from 'react-redux';
* export default connect(  mapStateToProps, { action1, action2, action3 } )(ShoppingList);
* Actions are mapped to the component as props. Call using: this.props.action()
* Actions are organised in the src/actions folder: example: itemActions()
```
import { GET_ITEMS, ADD_ITEM, DELETE_ITEM, ITEMS_LOADING } from "./types";
export const getItems = () => {
  return { type: GET_ITEMS };
};
export const deleteItem = id => {
  return { type: DELETE_ITEM, payload: id };
};

```
### The process flow for an action
* Component calls the an action: e.g. getItems
* The action type is identified from the types listed (src/actions/types.js)
* The action creator returns the TYPE and the PAYLOAD to the Reducer
* The reducer selects the function for the TYPE, and uses the PAYLOAD to update/return state information
* Note: Debug with Redux Chrome extension - Select State TAB on RHS panel to view state information

## Connecting The Back End - with REDUX

## Deployment


## References
* [MERN Shopping List - Back End](https://www.youtube.com/watch?v=5yTazHkDR4o&list=PLillGF-RfqbbiTGgA77tGO426V3hRF9iE&index=2)
* [MERN- Setup concurrent load and Install React Strap - VideoPt2](https://youtu.be/R54neaLznFA)
* [MERN- Shopping list with no Redux - VideoPt3](https://youtu.be/R54neaLznFA)
* [MERN- Shopping List - Source Code](https://github.com/bradtraversy/mern_shopping_list)
* [MERN - Redux -Shopping List - VideoPt5](https://www.youtube.com/watch?v=iI5h4-pChho&t=179s)
* [MERN - Redux-Thunk-Async Access to API - VideoPt7](https://youtu.be/431EvDGKwks) - Skip to 4:00 mins

* [React Express Starter - Source Code](https://github.com/bradtraversy/react_express_starter)