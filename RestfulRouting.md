# A REST Back End Server
# Objectives
* Why is REST
* 7 Restful Routes
* Implement a BLOG 
1. Its convention: everybody uses the same standard
![7 restful routes](https://miro.medium.com/max/3455/1*slrwqTXKO6evtPn5YVWR2Q.png)
2. Initial Setup 
```
var bodyParser = require("body-parser");
var mongoose = require("mongoose");
var express = require("express");
var app = express();

mongoose.connect("mongodb://localhost/restful-blog-app");
app.set("view engine", "ejs");
app.use(express.static("public"));
app.use(bodyParser.urlencoded({ extended: true }));
var blogSchema = new mongoose.Schema({
  title: String,
  image: String,
  created: { type: Date, default: Date.now }
});
var Blog = mongoose.model("Blog", blogSchema);
Blog.create({
  title: "Test blog",
  image:
    "https://images.pexels.com/photos/1108099/pexels-photo-1108099.jpeg?auto=compress&cs=tinysrgb&dpr=2&w=500",
  body: "Hello this is a blog post"
});

//RESTFUL routes

app.listen(process.env.Port, process.env.IP, function() {
  console.log("Server is running");
});

```
3. Initial Test of the setup Colt #308
* Note the test code
```
Blog.create({
  title: "Test blog",
  image:
    "https://images.pexels.com/photos/1108099/pexels-photo-1108099.jpeg?auto=compress&cs=tinysrgb&dpr=2&w=500",
  body: "Hello this is a blog post"
});
```
* Turn on mongo
```
mongo
use restful-blog-app
show collections
db.blogs.find()

```