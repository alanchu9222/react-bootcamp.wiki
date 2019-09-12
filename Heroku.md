# Deleting an application on Heroku
* Select Settings tab.
* Scroll down to find the Delete button
* Enter App name to confirm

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
