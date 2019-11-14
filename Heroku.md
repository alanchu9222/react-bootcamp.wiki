## Use Git hub pages for alternative host
* Github pages is faster since it is not based on dynos
* Move react apps to github pages
* There is a workaround for keeping the dyno alive and no going to sleep for a server based application
* [How to prevent Heroku app from going to sleep (node application)](https://hackernoon.com/how-to-prevent-your-free-heroku-dyno-from-sleeping-dggxo3bi2)
* Simple step to deploy React App on github pages [Heroku-React-Deploy](https://reactgo.com/deploy-react-app-github-pages/)
# Deploy for production on Heroku
* [Deploy with serve package](https://medium.com/quick-code/deploying-production-build-of-react-app-to-heroku-2548d8bf6936)
* [Jeremy Gottfried](https://medium.com/jeremy-gottfrieds-tech-blog/tutorial-how-to-deploy-a-production-react-app-to-heroku-c4831dfcfa08)
1. npm install serve
2. update package.json with following
```
  "scripts": {
    "dev": "react-scripts start",
    "start": "serve -s build",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject",
    "heroku-postbuild": "npm run build"
  }
```
3. git commit and push to heroku
4. heroku restart
# Deleting an application on Heroku
* Select Settings tab.
* Scroll down to find the Delete button
* Enter App name to confirm

# Renaming an App in Heroku
```
$ heroku apps:rename foozball
Renaming gentle-mesa-5445 to foozball... done
http://foozball.herokuapp.com/ | git@heroku.com:foozball.git
Git remote heroku updated
```
# Remote command line instructions for heroku
```
C:\work\react-bootcamp\15_FOOD_TRUCK>heroku run ls
Running ls on ⬢ blooming-mountain-61595... up, run.9773 (Free)
Readme.txt     app.js      models        package-lock.json  public  seed.js       views
Readme_v2.txt  middleware  node_modules  package.json       routes  seed_colt.js  yelp_v12.zip  
```
# Deploying Node express Application to Heroku
* Check that it works on localhost: node App.js
* git init / git add . /git commit .
```
heroku create
Creating app... done, ⬢ blooming-mountain-61595
https://blooming-mountain-61595.herokuapp.com/ | https://git.heroku.com/blooming-mountain-61595.git
```
* Add the start script to package.json
```
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node app.js"
  },
```
* Changing Mongo Server from localhost to cloud MongoDB Atlas (Step 1)
* Find the Connection string: MongoDB Atlas
```
Clusters: Connect: Connect Your Application
Connection string is provided in the pop-up screen
FILL IN THE <username> <password> <database_name>
Example: database_name = mern_shopping
mongodb+srv://<username>:<password>@cluster0-vgrym.mongodb.net/<database_name>?retryWrites=true&w=majority
```
* Changing Mongo Server from localhost to cloud MongoDB Atlas (Step 2)
* Replace the reference to localhost in App.js
```
//mongoose.connect('mongodb://localhost:27017/yelp_camp_v3', { useNewUrlParser: true });
mongoose.connect('mongoURI: 'mongodb+srv://<username>:<password>@cluster0-vgrym.mongodb.net/<appname>?retryWrites=true&w=majority' , { useNewUrlParser: true });

```
* Use environment variable process.env.PORT for port number
```
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`Our app is running on port ${ PORT }`);
});
```
* Test on local machine: node app.js
* Inspect the result: https://localhost:3000
* git add App.js
* git commit .
* git push heroku master



# Deploying MERN Application to Heroku
* client/package.json refers to a build script that handles building of the React Application
* cd client
* npm run build
* observe output is generated in client/build folder
* index.html points to a file /static/js/main.232232.js 
* Delete /client/build folder
* Edit server.js file in the app folder. To route to the React App if the routes are not defined in the express App.
```
// Use routes
App.use('/api/items', items)

// Serve static assets if we are in production
if (process.env.NODE_ENV === 'production') {
    app.use(express.static('client/build'))
    app.get('*',(req,res)=>{
        res.sendFile(path.resolve(__dirname,'client','build', 'index.html'));
    }
```
* Edit the package.json file - to include a post-build script
```
  "scripts": {
    "client-install":"npm install --prefix client",
    "start": "node server.js",
    "server": "nodemon server.js",
    "client": "npm start --prefix client",
    "dev": "concurrently \"npm run server\" \"npm run client\"",
    "heroku-postbuild":"NPM_CONFIG_PRODUCTION=false npm install --prefix client && npm run build --prefix client"
  },
```
* Install Heroku CLI
* Signup/Login Heroku
* At command line:
```
heroku login
heroku create
Creating app... done, ⬢ nameless-eyrie-19241
https://nameless-eyrie-19241.herokuapp.com/ | https://git.heroku.com/nameless-eyrie-19241.git
```
* Go to heroku website for the given app. Select the tab for DEPLOY. Follow instructions as follows.
```
git init
heroku git:remote -a nameless-eyrie-19241
git add .
git commit -am 'Version 1.0.0'
git push heroku master
```
* Run the app https://nameless-eyrie-19241.herokuapp.com/

# Custom Domain name
* Select the tab for Settings: Scroll down to add domain
* Point the dns to heroku (refer to instructions on the heroku page)

# Deploying node.js application to Heroku

# Deploying React application to Heroku

# Port number in Node JS application

```
const port=process.env.PORT || 5000
App.listen(port, ()=>console.log(`Server started on port ${port}`))
```
**Deployment**

[React App Deployment](https://dev.to/smithmanny/deploy-your-react-app-to-heroku-2b6f)

[MERN Deployment](https://youtu.be/71wSzpLyW9k)
