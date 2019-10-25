**Node JS Express API Server**
* [Whitelist IP address for Heroku](https://stackoverflow.com/questions/42229390/connecting-to-mongodb-using-mongoose-and-fixie-heroku-add-on)
* [REST API with MongoDB](https://www.thepolyglotdeveloper.com/2018/09/developing-restful-api-nodejs-mongodb-atlas/)
* Setup a node express app (use mongodb without mongoose)
```
npm init -y
npm install express
npm install body-parser
npm install mongodb
```
* express (framework) body-parser (parse http responses) mongodb (database driver)
* app.js
```
const Express = require("express");
const BodyParser = require("body-parser");
const MongoClient = require("mongodb").MongoClient;
const ObjectId = require("mongodb").ObjectID;

var app = Express();

app.use(BodyParser.json());
app.use(BodyParser.urlencoded({ extended: true }));

app.listen(3000, () => {});
```
* MongoClient (to establish connection) ObjectId (to access document Ids) BodyParser (configure to parse url-json)
* Run the program
```
node app.js
```
* What is the Connection String?
* ALWAYS REMEMBER: The Name of the Database must be specified in the connection string
* Login - Cluster (left panel) - Cluster0 (right panel) - Connect - Connect your application (Popup)
```
mongodb+srv://alanchu:<password>@cluster0-vgrym.mongodb.net/salsa-studio?retryWrites=true&w=majority
``` 
* Add code to establish connection
```
const Express = require("express");
const BodyParser = require("body-parser");
const MongoClient = require("mongodb").MongoClient;
const ObjectId = require("mongodb").ObjectID;

const CONNECTION_URL = "mongodb+srv://<USERNAME>:<PASSWORD>@nraboy-sample-a22jr.mongodb.net/test?retryWrites=true";
const DATABASE_NAME = "example";

var app = Express();

app.use(BodyParser.json());
app.use(BodyParser.urlencoded({ extended: true }));

var database, collection;

app.listen(3000, () => {
    MongoClient.connect(CONNECTION_URL, { useNewUrlParser: true }, (error, client) => {
        if(error) {
            throw error;
        }
        database = client.db(DATABASE_NAME);
        collection = database.collection("people");
        console.log("Connected to `" + DATABASE_NAME + "`!");
    });
});
```
* Test with curl
```
curl -X POST -H 'content-type:application/json' -d '{ "video":"100" }' http://localhost:3000/streams/new
curl -d '{"key1":"value1", "key2":"value2"}' -H "Content-Type: application/json" -X POST http://localhost:3001/streams/new
curl -H 'content-type:application/json' -d '{ "video":"100" }' -X POST http://localhost:3000/streams/new

``` 

* [Whitelist IP address for Heroku](https://stackoverflow.com/questions/42229390/connecting-to-mongodb-using-mongoose-and-fixie-heroku-add-on)
* [REST API with MongoDB](https://www.thepolyglotdeveloper.com/2018/09/developing-restful-api-nodejs-mongodb-atlas/)
* 
* 

**Mongo Stitch API Server**

* [Setup for anonymous authentication](https://www.youtube.com/watch?v=aBUfQtuydTM)

*

*

**Simple API Server**
* Reference Grider #239
* Warning: hosting this on Heroko will not work: The server is switched off when not in use. The jason.db file in the memory will be wiped out when that happens.
* Works really well for testing API on local dev machine 
* Json Server - setup process
```
json-server -p 3001 -w db.json
```
* Or define npm start as "node server.js"
* where server.js is below
```
const jsonServer = require("json-server");
const server = jsonServer.create();
const router = jsonServer.router("./db.json");
const middlewares = jsonServer.defaults();
const port = process.env.PORT || 3001;

server.use(middlewares);
server.use(router);
server.listen(port);

```
* Json Server - test process
```
https://localhost:3001/streams
https://salsa-json-server.herokuapp.com/streams
```
**Hello World Projects**
* [MongoDB Hello World](https://github.com/alanchu9222/react-bootcamp/wiki/MongoDB)
* [MERN Hello World](https://github.com/alanchu9222/react-bootcamp/wiki/MERN-Quick-Reference)
* [API Hello World](https://github.com/alanchu9222/react-bootcamp/wiki/API-Quick-Reference)
* [Express Hello World](https://github.com/alanchu9222/react-bootcamp/wiki/Express-Quick-Reference)
* [Tic Tac Toe Basic](https://github.com/alanchu9222/react-bootcamp/wiki/TicTacToeBasic)
* [To do list Basic](https://github.com/alanchu9222/react-bootcamp/wiki/TodoListBasic)
* [To do list React](https://github.com/alanchu9222/react-bootcamp/wiki/TodoListReact)
* [To do list Mongo](https://github.com/alanchu9222/react-bootcamp/wiki/TodoListMongo)
* [Rest Server - Colt Steele - 31](https://github.com/alanchu9222/react-bootcamp/wiki/RestfulRouting)
* [Rest Client - Steven Grider - 14](https://github.com/alanchu9222/react-bootcamp/wiki/RestClient)

# UI - zero to 100 in 4hrs
* Tic Tac Toe
* Standard Layout Template (Navbar, Responsive, Cards)
* Progress Bar


# API - zero to 100 in 4hrs
* API Tester
* Authentication
* Database tester - MongoDB
* Database tester - Firebase
* GraphQL

