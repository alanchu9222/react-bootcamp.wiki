# Setting an Environment Variable in Linux
* The OS has shell variables and environment variables: we want to set up the environment variable for use with the web app
* for security reasons - the key shall not be exposed in the source code.
* On the OS
```
export GEOCODER_API_KEY=my-key
```
* To ensure it persists when the system is power cycled: update the environment config script
* sudo -H gedit /etc/environment
```
GEOCODER_API_KEY="my-key"
```
* In heroku:
```
heroku config:set GEOCODER_API_KEY="my-key"
```
# Use dotenv to store API keys for a Web Application
* npm install dotenv --save
* in the application (e.g. app.js)
```
require('dotenv').config()
```
* create a file: '.env'
```
GEOCODER_API_KEY="my-key"
```

# Reference
* [YelpCamp-GoogleMapAPI-Refer 8:00](https://www.youtube.com/watch?v=B4OuCjQLJ9k)
* [Node GeoCoder APIKey in Web App-Refer 19:45](https://www.youtube.com/watch?v=B4OuCjQLJ9k)