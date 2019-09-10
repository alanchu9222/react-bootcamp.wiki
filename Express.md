# structure
* server.js
* /config/keys.js
* /models/Item.js
* /routes/api/items.js

# server.js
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
# routes/api/items.js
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

// @route  POST api/items
// @desc   Create a Post
// @access Public
router.post('/', (req,res) => {
    const newItem= new Item({
        name:req.body.name
    })
    newItem.save().then(item=>res.json(item))
})

// @route  DELETE api/items
// @desc   Delete a Post
// @access Public
router.delete('/:id', (req,res) => {
    Item.findById(req.params.id)
    .then(item=>item.remove().then(()=>res.json({success:true})))
    .catch(err=>res.status(400).json({success:false}))
})

module.exports = router;

```
# models/Item.js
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

# config/keys.js
```
module.exports = {
  mongoURI: 'mongodb+srv://<username>:<password>@cluster0-vgrym.mongodb.net/test?retryWrites=true&w=majority' 
}
```

# Express [API](https://expressjs.com/en/api.html)

* use
* Router().get
* Router().post
* listen