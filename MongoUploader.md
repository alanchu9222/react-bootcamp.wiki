# Upload files to Mongo DB - Node JS project

* npm i express ejs body-parser mongoose multer multer-gridfs-storage gridfs-stream method-override
* npm i --save-dev nodemon
```
express : routing
ejs : html templates
body-parser : parse the forms
mongoose : interface to database
multer : upload the files
multer-gridfs-storage : upload the files
gridfs-stream : upload the files
method-override : to allow delete without using AJAX
```
* Update the package.json
```
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
```
* npm run dev to execute