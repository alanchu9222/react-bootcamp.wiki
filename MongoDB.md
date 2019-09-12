# Changing from localhost Mongo server to cloud Mongo server


MongoDB
# Mongoose [API](https://mongoosejs.com/docs/guide.html)
* save
* find
* sort
 

# DeprecationWarning: current URL string parser is deprecated,
* .connect(db,**{ useNewUrlParser: true,  useUnifiedTopology: true  }**)
```
const express = require("express");
const mongoose = require("mongoose");
const App = express();
const db = require('./config/keys').mongoURI;
mongoose
.connect(db,{ useNewUrlParser: true,  useUnifiedTopology: true  })
.then(()=>{console.log("mongo db connected")})
.catch(err=>console.log(err))
```

# References
[GoormIDE and Mongo Atlas](https://youtu.be/iJtOoeM_fS8)