# Three types of Authentication
## Setting Up GoogleAuth for Heroku
* [Setting up Google Auth for Heroku](https://medium.com/@naz_islam/how-to-authenticate-google-cloud-services-on-heroku-for-node-js-app-dda9f4eda798)
* Note: Common error
```
"Not a valid origin for the client: http://salsa-studio.herokuapp.com has not been whitelisted for client ID 765104961052-db3elogts44han2bk5rk69j0r9oous8p.apps.googleusercontent.com. Please go to https://console.developers.google.com/ and whitelist this origin for your project's client ID."
```
* Solution: Add Authorized JavaScript origins
 to whitelist the URL - as described in the error message above
* Note: When accessing the website use "https" and not "http"
* Observe that error in the message above

## Traditional
## OAuth for Servers
* A token is generated so the server can make requests on behalf of the user
* Used to access user data when they are not logged in
* Complicated, the server manages the flow
## OAuth for JS Browser Apps
* A token is generated so the browser can make requests on behalf of the user
* Used to access user data when they are logged in
* Simple: Google Javascript Libraries manage the workflow



# Three factors possible to authenticate a person
* Something that person KNOWS, the person IS, or the person HAS
* E.g. Knows: Password, DOB
* E.g. Is: "Fingerprint" "Face"
* E.g. Has: Access to phone number: Or Access to email address

## Two factor authentication : any two of the three
* [Course on Securing Node JS Apps](https://www.packtpub.com/au/web-development/securing-applications-nodejs-video)