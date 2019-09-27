### GAPI documentation for Javascript
* [GAPI Docs](https://github.com/google/google-api-javascript-client)
## Workflows for Authentication
### Setting Up OAuth
1. Create a new project on console.developers.google.com
2. Setup an OAuth Confirmation Screen
3. Generate OAuth CLient ID
4. Install Googles API library, Initialize it with OAuth CLient ID
5. Make sure lib gets called whenever user clicks on the Login button
6. Ref: Grider 209@0:30

### Install Google API Library
* Update the file /public/index/html
* insert the following in the head section
```
    <script src="https://apis.google.com/js/api.js"></script>
```
* Test: run the app. npm start
* Open the console: type gapi
* Expect the response of an object {Load}
## Workflows for APIs