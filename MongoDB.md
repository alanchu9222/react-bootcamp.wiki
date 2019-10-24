# MongoDB vs SQL
* [Why use MongoDB instead of SQL](https://www.youtube.com/watch?v=EE8ZTQxa0AM)
* The problem with SQL
1. Complex: hard to design (Database design and management of multiple tables)
2. Hard to Understand (Relationship between tables)
3. Not efficient (One record - many tables)
* The solution: MongoDB
1. A record is a document
2. Three architectural features removed from application domain 
```
- Fault Tolerance (Distributed multiple servers - redundancy)
- Scalability (More data - more servers
- Proximity to user (Data can be served anywhere in the world - close to the user)
```
* MongoDB on the cloud
1. Atlas
2. Available on AWS, Azure, Google Cloud

# Changing from localhost Mongo server to cloud Mongo server
* Note: If you get this error: got to windows task manager. Under Processes: Kill the node task
```
getting an error- listen EADDRINUSE :::3000 on windows machine
```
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
* Note: whitelist is set to 0.0.0.0/0
* Any port any IP Address

## Express - Hello World
* Confirm Node/Express is running properly on localhost.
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
## Mongo - Hello World
* Confirm Node/Express can connect to MongoDB Atlas server.
* Setup mongoDB (refer top of document) - get the connection string
* Install mongoose
* Update App JS as below.
```
const express = require("express");
const mongoose = require("mongoose");
mongoose
  .connect(
    "mongodb+srv://alanchu:<password>@cluster0-vgrym.mongodb.net/test?retryWrites=true&w=majority",
    {
      useNewUrlParser: true,
      useCreateIndex: true
    }
  )
  .then(() => {
    console.log("connected to db");
  })
  .catch(err => {
    console.log("Error:" + err.message);
  });
const app = express();
app.get("/", (req, res) => {
  res.send("Is this thing running?");
});

app.listen(3000, () => {
  console.log("App listening on port 3000");
});
```
* Write to the database
```
const PostSchema = new mongoose.Schema({
  title: String,
  description: String
});

const Post = mongoose.model("Post", PostSchema);

app.get("/", async (req, res) => {
  let post = await Post.create({
    title: "Test",
    description: "This is also a test"
  });
  res.send(post);
});
```

* Result
```
{
"_id": "5da93ccf1dd2ad1cd806f081",
"title": "Test",
"description": "This is also a test",
"__v": 0
}
```