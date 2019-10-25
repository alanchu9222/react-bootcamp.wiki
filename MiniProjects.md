**Node JS Express API Server**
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
