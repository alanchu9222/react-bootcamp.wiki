* [Deploy Json-server on Heroku](https://spin.atomicobject.com/2018/10/08/mock-api-json-server/)
* [json-server-heroku](https://github.com/jesperorb/json-server-heroku)
* package.json
```
{
  "name": "json-server-test",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "devDependencies": {
    "json-server": "^0.14.0"
  }
}
```
* server.js
```
const jsonServer = require('json-server');
const server = jsonServer.create();
const router = jsonServer.router('./db.json');
const middlewares = jsonServer.defaults();
const port = process.env.PORT || 3000;

server.use(middlewares);
server.use(router);
server.listen(port);
```
*