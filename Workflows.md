### GAPI documentation for Javascript
* [GAPI Docs](https://github.com/google/google-api-javascript-client)
* [GAPI Getting Started](https://medium.com/google-cloud/gapi-the-google-apis-client-library-for-browser-javascript-5896b12dbbd5)
* [GAPI Authentication](https://github.com/google/google-api-javascript-client/blob/master/docs/auth.md)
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