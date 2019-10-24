**Simple API Server**
* Reference Grider #239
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
