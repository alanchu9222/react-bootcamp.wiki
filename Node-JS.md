## Create a new project
* npm init

## Install packages
* npm install --save express ejs

## Standard Workflow
* Create project
* Install packages
* Create app.js
* Import packages including express: const express = require ('express');
* const app = express();
* app.listen(3000, function() {	console.log('Listening on port 3000'); });
* insert commands to route user get() and post() requests: each route has an associate callback function



## Execute the Application
* node app.js

## Structure of an application
* middleware
* models
* public
* routes
* views

## Preferred code editor
* Goorm IDE [GOORM](https://ide.goorm.io/)

## GOORM User Interface Notes
* From the landing page select Dashboard to get started
* From the dashboard: launch the IDE with [RUN] launch a terminal with [Terminal]
* From the dashboard: find the [configure] icon - Under the Settings Page, Scroll down to the Network Settings:
Look for Port 3000 URL. 

## Workflow with GOORM IDE
* Run Mongo server: mongod
* Run the node express app: node app.js

# Importing an API key
* at /config/keys.js
```
module.exports = {
  mongoURI: 'mongodb+srv://<username>:<password>@cluster0-vgrym.mongodb.net/test?retryWrites=true&w=majority' 
}
```
* at server.js
```
const db = require('./config/keys').mongoURI;
```
# Using Promise for connecting to MongoDB
```
mongoose
.connect(db)
.then(()=>{console.log("mongo db connected")})
.catch(err=>console.log(err))
```
# Running a script in package.json
```
npm run <name of server.js file>
```