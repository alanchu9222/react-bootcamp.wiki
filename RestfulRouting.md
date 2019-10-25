# A REST Back End Server
# Objectives
* Why is REST
* 7 Restful Routes
* Implement a BLOG 
1. Its convention: everybody uses the same standard
![7 restful routes](https://miro.medium.com/max/3455/1*slrwqTXKO6evtPn5YVWR2Q.png)
###[new][create]
[index][show]
[edit][update]
[destroy]###
### Initial Setup - set up the structure of the application and key components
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
* Note: npm install ejs (else get error, cannot find ejs module)
* Note: set port number to 3000 on local machine

### Render responses with Express - Fully test all the moving parts
1. Create folder "views" to contain EJS files: add file index.ejs
```
<h1>Hello blog!</h1>
```
2. Add to app.js
```
//RESTFUL routes
app.get("/", function(req, res) {
  res.redirect("/blogs");
});

app.get("/blogs", function(req, res) {
  res.render("index");
});

```
3. Update the code for [**INDEX**] Notice that the callback function has error as first argument, second argument contains the return information form database query
```
app.get("/blogs", function(req, res) {
  Blog.find({}, function(err, blogs) {
    if (err) {
      console.log("ERROR!");
    } else {
      res.render("index", { blogs: blogs });
    }
  });
});
```
4. EJS for ***INDEX***
```
            <% blogs.forEach(function(blog){ %>
                <div class="item">
                    <div class="image">
                        <img src="<%= blog.image %>" >
                    </div>
                    <div class="content">
                         <a class="header" href="/blogs/<%= blog._id %>"><%=blog.title%></a>
                         <div class="meta">
                             <span><%= blog.created.toDateString() %></span>
                         </div>
                         <div class="description">
                             <p><%- blog.body.substring(0, 100) %>...</p>
                         </div>
                         <div class="extra">
                             <a class="ui floated basic violet button" href="/blogs/<%= blog._id %>">
                                 Read More
                                 <i class="right chevron icon"></i>
                             </a>
                         </div>
                    </div>
                </div>
            <% }) %>

```