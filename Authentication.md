## Firebase Authentication (Ref: Net Ninja #2)
1. FrontEnd connects to back via Firebase SDK
2. User sign-up or login form captures user credentials
3. Form submit -> Login/Signup Method of the Firebase SDK
4. Firebase returns an authentication token
5. The front end uses token to access further information
6. Firebase maintains the session until a logout is performed.
7. Refreshing the page does not lose the session.
8. Options available
```
Email/password
Google
Facebook
Giyhub
Etc
```
## Passport Authentication with Express JS (Ref: Net Ninja Oauth Authentication)
* What is OAuth: Using third party sources

## GoogleAuth2 Authentication


## Setting Up GoogleAuth for Heroku
* [Setting up Google Auth for Heroku](https://medium.com/@naz_islam/how-to-authenticate-google-cloud-services-on-heroku-for-node-js-app-dda9f4eda798)
* Note: Common error
```
"Not a valid origin for the client: http://salsa-studio.herokuapp.com 
has not been whitelisted for client ID xxx.apps.googleusercontent.com. 
Please go to https://console.developers.google.com/ 
and whitelist this origin for your project's client ID."
```
* Solution: Add Authorized JavaScript origins
 to whitelist the URL - as described in the error message above
* Note: When accessing the website use "https" and not "http"
* Observe that error in the message above
# Three types of Authentication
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