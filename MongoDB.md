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

## Express - Hello World

1. Create App.js
```
const express = require("express");
const app = express();
app.get("/", (req, res) => {
  res.send("Is this thing running?");
});

app.listen(3000, () => {
  console.log("App listening on port 3000");
});

```
2. npm init -Y (yes to all defaults)
3. npm i express
4. node App.js
5. Browser URL: localhost:3000
```
Is this thing running?
```
