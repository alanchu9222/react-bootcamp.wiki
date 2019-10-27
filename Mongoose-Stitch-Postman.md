* Why use mongoose instead of mongodb package in an express app
```
Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. 
It manages relationships between data, provides schema validation, 
and is used to translate between objects in code and the representation of 
those objects in MongoDB
```
1. Mongoose works on the database schema: the commands are designed to operate on the object model
2. mongodb is a database driver: the commands are the same as mongodb
* Pros and Cons
[Why use mongoose](https://stackoverflow.com/questions/28712248/difference-between-mongodb-and-mongoose)

### REST API - mongoose vs mongodb
* [MongoDB Example](https://www.sitepoint.com/deploy-rest-api-in-30-mins-mlab-heroku/)
* Mongoose Example: Colt - Blog-Restful-Routing - #310
```
var bodyParser = require("body-parser"),
methodOverride = require("method-override"),
expressSanitizer = require("express-sanitizer"),
mongoose       = require("mongoose"),
express        = require("express"),
app            = express();

// APP CONFIG
mongoose.connect("mongodb://localhost/restful_blog_app");
app.set("view engine", "ejs");
app.use(express.static("public"));
app.use(bodyParser.urlencoded({extended: true}));
app.use(expressSanitizer());
app.use(methodOverride("_method"));

// MONGOOSE/MODEL CONFIG
var blogSchema = new mongoose.Schema({
    title: String,
    image: String,
    body: String,
    created: {type: Date, default: Date.now}
});
var Blog = mongoose.model("Blog", blogSchema);

// RESTFUL ROUTES

app.get("/", function(req, res){
   res.redirect("/blogs"); 
});

// INDEX ROUTE
app.get("/blogs", function(req, res){
   Blog.find({}, function(err, blogs){
       if(err){
           console.log("ERROR!");
       } else {
          res.render("index", {blogs: blogs}); 
       }
   });
});

// NEW ROUTE
app.get("/blogs/new", function(req, res){
    res.render("new");
});

// CREATE ROUTE
app.post("/blogs", function(req, res){
    // create blog
    console.log(req.body);
    console.log("===========")
    console.log(req.body);
    Blog.create(req.body.blog, function(err, newBlog){
        if(err){
            res.render("new");
        } else {
            //then, redirect to the index
            res.redirect("/blogs");
        }
    });
});

// SHOW ROUTE
app.get("/blogs/:id", function(req, res){
   Blog.findById(req.params.id, function(err, foundBlog){
       if(err){
           res.redirect("/blogs");
       } else {
           res.render("show", {blog: foundBlog});
       }
   })
});

// EDIT ROUTE
app.get("/blogs/:id/edit", function(req, res){
    Blog.findById(req.params.id, function(err, foundBlog){
        if(err){
            res.redirect("/blogs");
        } else {
            res.render("edit", {blog: foundBlog});
        }
    });
})


// UPDATE ROUTE
app.put("/blogs/:id", function(req, res){
    req.body.blog.body = req.sanitize(req.body.blog.body)
   Blog.findByIdAndUpdate(req.params.id, req.body.blog, function(err, updatedBlog){
      if(err){
          res.redirect("/blogs");
      }  else {
          res.redirect("/blogs/" + req.params.id);
      }
   });
});

// DELETE ROUTE
app.delete("/blogs/:id", function(req, res){
   //destroy blog
   Blog.findByIdAndRemove(req.params.id, function(err){
       if(err){
           res.redirect("/blogs");
       } else {
           res.redirect("/blogs");
       }
   })
   //redirect somewhere
});

app.listen(process.env.PORT, process.env.IP, function(){
    console.log("SERVER IS RUNNING!");
})
```
## API Endppoints
* GET /salsa /salsa/:id
* POST /salsa
* PUT /salsa/:id
* PATCH /salsa/:id
* DELETE /salsa/:id

## Summary
### Object Example
* [Stitch web hook example](https://docs.mongodb.com/stitch/services/http/#example-webhook-function)
```
One Video = {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-01.mp4",
      "title": "Outside Turn Pattern 1",
      "description": "Outside Turns, Body Roll, Cross Body Lead",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 28,
      "bookmark1": "Outside Turn",
      "bookmark2": "Cross Body Lead",
      "bookmark3": "Outside Turn, Haircomb",
      "bookmark4": "Haircomb, Cross Body,  Block Clock",
      "time1": "4",
      "time2": "10",
      "time3": "15",
      "time4": "21"
    }
```
### Object Schema
```
   {
      "url": <string>,
      "title": <string>,
      "description": <string>,
      "category": <string>,
      "userId": <string>,
      "id": <ObjectId>,
      "bookmark1": <string>,
      "bookmark2": <string>,
      "bookmark3": <string>,
      "bookmark4": <string>,
      "time1": <string>,
      "time2": <string>,
      "time3": <string>,
      "time4": <string>
    }
```

* Setup for mongoose
```
// MONGOOSE/MODEL CONFIG
var videoSchema = new mongoose.Schema({
    title: String,
    image: String,
    body: String,
    created: {type: Date, default: Date.now}
});
var SALSA = mongoose.model("videos", videoSchema);
```
### GET /salsa /salsa/:id
* mongodb
```
db.collection(videos).findOne({ _id: new ObjectID(req.params.id) }, function(err, doc) {})
db.collection(videos).find({}).toArray(function(err, doc) {})
```
* mongoose
1. SALSA.find({id:123}, function(err, result) {})
2. SALSA.find({})
* Mongo DB stitch - get One
```
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const mycollection = mongodb.db("salsa-studio").collection("videos");
  const id = parseInt(payload.query.id,10);
  return mycollection.findOne({id:id});
};
```
* Mongo DB stitch - get All
```
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const mycollection = mongodb.db("salsa-studio").collection("videos");
  return mycollection.find({}).toArray();
};

```
### POST /salsa
* Mongoose
* SALSA.create(req.body.video, function(err, result) {})

* Stitch Hook
```
// This function is the webhook's request handler.
exports = function(payload, response) {
  var queryArg = payload.query.arg || '';
  var body = {};
  
  if (payload.body) {
  body = EJSON.parse(payload.body.text());
    console.log(payload.body.text());
  
    const getNextValue = context.functions.execute("getNextSequenceValue");
    getNextValue
    .then(id => {
      body.id = id.value;
      var atlas = context.services.get("mongodb-atlas");
      var videos= atlas.db("salsa-studio").collection("videos");
      videos.insertOne(body)
      .then(result=>{response.setStatusCode(201);})
      .catch(e=>{
        console.log("Error adding video doc: " + e);
        response.setStatusCode(500);
      });
    });
  }
};
```
* Test Pattern for POSTMAN
```
{
    "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-03.mp4",
    "title": "Outside Turn Pattern 3",
    "description": "Outside Turn Pattern 3",
    "category": "ELPASO TURNS",
    "userId": "108679154753113632797"
}
```
* Stitch Function: getNextVideoId
```
exports = function getNextVideoId(){
   const mongodb = context.services.get("mongodb-atlas");
   const mycollection = mongodb.db("salsa-studio").collection("counters");
   return mycollection.findOneAndUpdate({"name":"video-counter"}, {'$inc' : { 'value' : 1 } })
   .then( console.log("Successfully updated counter"))
   .then( mycollection.findOne({"name":"video-counter"})
   .then( result=>{console.log("New id = "+result.value);
        return result.value;  
    })) .catch(err => console.error(`Failed to find counter`)
    );

};
```
* Proper handling of the Promise: wait for the result, and send back the response
```
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const requestLogs = mongodb.db("test").collection("requestlogs");
  requestLogs.insertOne({
    body: EJSON.parse(payload.body.text()),
    query: payload.query
  }).then(result => {
    response.setStatusCode(201);
    response.setBody(result.insertedId);
  })
};
```
### PUT /salsa/:id

* Mongoose
```
SALSA.findByIdAndUpdate(req.params.id, req.body.video, function(err, result){})
```
* MongoDB
```
 db.collection(videos).updateOne({_id: new ObjectID(req.params.id)}, req.body, function(err, doc) {});
```
* Stitch - Update
```
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const videos= mongodb.db("salsa-studio").collection("videos");
    const id = parseInt(payload.query.id,10);
  var body = {};
  if (payload.body) {
  body = EJSON.parse(payload.body.text());
  }    
  body.id = id;
  videos.updateOne({id:id}, body)
    .then(result=>{response.setStatusCode(204);})
    .catch(e=>{
      console.log("Error updating video doc: " + e);
      response.setStatusCode(500);
    }
  );
};

```
### DELETE /salsa/:id
* Mongoose
```
SALSA.findByIdAndRemove(req.params.id, function(err){});
```
* MongoDB
```
db.collection(videos).deleteOne({_id: new ObjectID(req.params.id)}, function(err, result) {});
```
* Stitch
```
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const videos= mongodb.db("salsa-studio").collection("videos");
  const id = parseInt(payload.query.id,10);

    try {
      videos.updateOne({id: id}, payload.body);
    } catch (e) {
      console.log("Error deleting video doc: " + e);
      return e.message();
    }
};

```
* PATCH instead of PUT 
```
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const videos= mongodb.db("salsa-studio").collection("videos");
    const id = parseInt(payload.query.id,10);
  var body = {};
  if (payload.body) {
  body = EJSON.parse(payload.body.text());
  }    
  body.id = id;
  console.log("this is the body "+body.category);
  videos.updateOne({id:id}, {$set:body})
      .then(result=>{response.setStatusCode(204);})
      .catch(e=>{
        console.log("Error patching video doc: " + e);
        response.setStatusCode(500);
      });

};
```
## Setting response codes for stitch
* [Response codes with mongodb stitch](https://gist.github.com/RWaltersMA/163d90adc84419c4bf7b72bd058bece5)
```
exports = function(payload,response) {
  
  const mongodb = context.services.get("mongodb-atlas");
  const sensordata = mongodb.db("iotdb").collection("sensordata");
  
  var body = {};
  if (payload.body) {
    
    try{
      
    const document = EJSON.parse(payload.body.text());
    //sample document:{ "device" : "TempSensor1", "sample_date" : "2018-09-03", "value" : "72.5", "time" : "1536011844" }
    var sample={val:Number(document.value), time: Number(document.time) };
    var day=new Date(document.sample_date);
    
    sensordata.updateOne({"device":document.device,nsamples:{$lt:200},day:day},
                 {"$push":{samples:sample},
                  "$min":{first:sample.time},
                  "$max":{last:sample.time},
                  "$inc":{nsamples:Number(1)}},
                  {upsert:true}
              
                 ).then(result => {
    response.setStatusCode(201);
  });
    }
    catch(err) {
      console.log(err);
      response.setStatusCode(500);
    }
  
  }
};
```
### Detecting HTTP method on incoming requests - Stitch
```
exports = function(payload, response) {
  switch(context.request.httpMethod) {
    case "GET": { /* Handle GET requests */ }
    case "POST": { /* Handle POST requests */ }
    case "PUT": { /* Handle PUT requests */ }
    case "DELETE": { /* Handle DELETE requests */ }
    case "PATCH": { /* Handle PATCH requests */ }
    default: {}
  }
}
```
* [Http Methods - Webhook](https://docs.mongodb.com/stitch/services/create-a-service-webhook/)
```
// This function is the webhook's request handler.
exports = function(payload, response) {
  const mongodb = context.services.get("mongodb-atlas");
  const videos = mongodb.db("salsa-studio").collection("videos");  
  var body = {};
  if (payload.body) {
    body = EJSON.parse(payload.body.text());
  }  
  switch(context.request.httpMethod) {
    case "GET": { /* Handle GET requests */ }
      {  
        const id = parseInt(payload.query.id,10);
        return videos.findOne({id:id});
      }
      break;
    case "POST": { /* Handle POST requests */ }
      {
        if (body) {
          console.log(payload.body.text());
          const getNextValue = context.functions.execute("getNextSequenceValue");
          getNextValue
          .then(id => {
            body.id = id.value;
            videos.insertOne(body)
            .then(result=>{response.setStatusCode(201);})
            .catch(e=>{
              console.log("Error adding video doc: " + e);
              response.setStatusCode(500);
            });
          });
        }
      }
      break;
    case "PUT": { /* Handle PUT requests */ }
      {
        const id = parseInt(payload.query.id,10);
        if (body) {
          body.id = id;
          videos.updateOne({id:id}, body)
          .then(result=>{response.setStatusCode(204);})
          .catch(e=>{
            console.log("Error updating video doc: " + e);
            response.setStatusCode(500);
          });
        }    
      } 
      break;
    case "DELETE": { /* Handle DELETE requests */ }
      {
        const id = parseInt(payload.query.id,10);
        try {
          videos.deleteOne({id:id});
        } catch (e) {
          console.log("Error deleting video doc: " + e);
          return e.message();
        }
      } 
      break;
    
    case "PATCH": { /* Handle PATCH requests */ }
      {
          const id = parseInt(payload.query.id,10);
          if (body) {
              body = EJSON.parse(payload.body.text());
              body.id = id;
              console.log("this is the body "+body.category);
              videos.updateOne({id:id}, {$set:body})
              .then(result=>{response.setStatusCode(204);
                
              })
              .catch(e=>{
                  console.log("Error patching video doc: " + e);
                  response.setStatusCode(500);
              });        
          }  
      } 
      break;
    default: {}
  }
} ; 
```

# Testing with Post Man
* [Post Man](https://github.com/alanchu9222/react-bootcamp/wiki/Testing-with-POST-Man)