## Whats the diff between Cookie based and Token based Authentication
* Get answer from Grider - advanced redux course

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
1. Sign in with Google button is presented in the UI
2. Google server presents a consent screen
3. The user signs in with their profile on Google
4. User confirms the scope of the authentication
5. Profile information is supplied to the application, so that the application can store the profile information
## Web Authentication on Node (Ref: Randall Deggs @ Youtube) - use client-sessions
1. login/signup/dashboard
2. Sessions: Refer to @16:51 in the video
3. During LOGIN/SIGN-UP: To set a cookie on a browser with a token session id contains the userId
```
<head>
{ "Set-Cookie":"session=1234; cookie2=123; cookie4=1234;"
}
</head>
```
4. The browser maintains the session by appending the cookie containing userId while session is still valid
```
<head>
{ "Cookie":"session=1234; cookie2=123; cookie4=1234;"
}
</head>
```
5. USING THIS IN NODE: Use client-sessions - Session support @23:00
* Turn on the cookie when SIGN UP or LOGIN.
```
app.use(sessions({
cookieName:"session",
secret:"blablabla",
duration: 30*60*1000; // 30 minutes
}))
```
* To set a cookie: (use automatically assigned by mongodb id for the user record)
```
req.session.userId = user._id;
```
* By detecting the session.userId: the application determines whether the user is logged in or otherwise.

## Password Hashing @32:00 - bcryptjs library
* Two rules @28:00:
(1) Same password always generate same hash 
(2) Given the hash, it is not possible to recreate the original password 

```
Popular hash algos: md5 (NOT GOOD), sha256 (NOT GOOD), bcrypt (SAFE)
```
1. SIGN UP: Store the encrypted password to the database 
* 14 is the strength of the encryption
```
let hash = bcrypt.hashSync(req.body.password, 14)
```
2. LOGIN: Decode the encrypted password the next time the user logs in 
```
bcrypt.compareSync(req.body.password, user.password)
```
### Using Middleware
* Refer to @36:00
### Cross site request forgery
* Refer to @39:00
### Security best practices
* Refer to @42:52
* Always use https
* Use cookie flsgs
1. httpOnly: true     // dont let JS access cookies
2. secure: true       // only set cookies for https
3. ephemereal: true   // destroy cookie when browser closes
* Wear helmet @45:00
### Security: use open source library
1. Passport local - requires a lot of work - risky
2.
3.
## Passport/passport-local Authentication - Colt #336
* Note: 300 strategies to authenticate
* Note: passport-local => username and password (strategy selected)
* Note: passport-local-mongoose (interface with mongoose)
* Express-session: package used to manage the session

1. The user data is serialized/deserialized from mongodb in order to embed in the session cookie 
2. node packages used:
* express-session to manage the cookies/session
* passport-local-mongoose to manage the connection between passport and mongo database
* passport-local is to manage authentication using the username and password stored in the mongo database (local strategy)
```
    "body-parser": "^1.19.0",
    "ejs": "^2.7.1",
    "express": "^4.17.1",
    "express-session": "^1.17.0",
    "passport": "^0.4.0",
    "passport-local": "^1.0.0",
    "passport-local-mongoose": "^5.0.1"
```

## GoogleAuth2 Authentication - Grider #207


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