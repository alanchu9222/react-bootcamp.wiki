MERN Quick Start

## Reusable express template 
* Create a project folder
1.	Create a folder MERN_SHOPPING_LIST
*	npm init
*	main: server.js
*	license: MIT license
*	author: Alan Chu
2.	npm i express mongoose body-parser concurrently
3.	npm I -D nodemon 
*  This means that nodemon is not included in the production build (i.e. during deployment)

4.	Edit package.json
*	Scripts:
*	“start”: “node server.js”
*  Remove the test script

5.	Create server.js
*	const express = require("express");
*	const mongoose = require("mongoose");
*	const bodyParser = require("body-parser");
*	const App = express();
*	// Body parser middleware
*	App.use(bodyParser.json());
6.	Create account with mlab/mongoDB atlas
7.	Login: Clusters:Collections:Add Database
*	Database: mern_shopping
*	Collection: mern_shopping
8.	Find the Connection string: MongoDB Atlas
*	Clusters: Connect: Connect Your Application
*	Connection string is provided in the pop-up screen
9. App.js
```
const express = require("express");
const mongoose = require("mongoose");
const bodyParser = require("body-parser");
const items = require('./routes/api/items')

const App = express();

// Body parser middleware
App.use(bodyParser.json());
// DB Config
const db = require('./config/keys').mongoURI;
// Connect to Mongo
mongoose
.connect(db,{ useNewUrlParser: true,  useUnifiedTopology: true  })
.then(()=>{console.log("mongo db connected")})
.catch(err=>console.log(err))
// Use routes
App.use('/api/items', items)

const port=process.env.PORT || 5000
App.listen(port, ()=>console.log(`Server started on port ${port}`))
```
10. keys.js
```
module.exports = {
  mongoURI: 'mongodb+srv://<username>:<password>@cluster0-vgrym.mongodb.net/test?retryWrites=true&w=majority' 
}
```
11. Create model file - Build the API for the Client to talk to the server  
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
12. Create routes/api/items.js for handling the API  - Build the API for the Client to talk to the server  
* routes file - use lowercase
* items.js
```
const express = require('express')
const router = express.Router()

// Item Model
const Item = require('../../models/Item');

// @route  GET api/items
// @desc   GET All Items
// @access Public
router.get('/', (req,res) => {
    Item.find()
    .sort({date:-1})
    .then(items=>res.json(items))
})

module.exports = router;
```
* App.js
```
const routes = require('./routes/api/items')
...
// Use routes
App.use('/api/items', items)
```

## References
[MERN Shopping List](https://www.youtube.com/watch?v=5yTazHkDR4o&list=PLillGF-RfqbbiTGgA77tGO426V3hRF9iE&index=2)