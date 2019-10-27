# Mongo DB - how to upload a JSON file to seed a database
* Get connection string 
* Install mongo db on local system
* Use following template from command line: database=salsa, collection:videos, Enter the correct password
```
mongoimport --uri "mongodb+srv://alanchu:<password>@cluster0-vgrym.mongodb.net/salsa-studio?retryWrites=true&w=majority" --collection videos --drop --file C:\work\deployment\salsa_heroku\api\db.json
```

* Sample file
```

  
    {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-01.mp4",
      "title": "Outside Turn Pattern 1",
      "description": "Outside Turns, Body Roll, Cross Body Lead",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 28,
      "bookmark1": "Outside Turn",
      "bookmark2": "Cross Body Lead",
      "bookmark3": "Outside Turn, Haircomb",
      "bookmark4": "Haircomb, Cross Body,  Block Clock",
      "time1": "4",
      "time2": "10",
      "time3": "15",
      "time4": "21"
    }
    {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-02.mp4",
      "title": "Outside Turns Pattern 2",
      "description": "Outside Turns Pattern 2",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 29
    }
    {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-03.mp4",
      "title": "Outside Turn Pattern 3",
      "description": "Outside Turn Pattern 3",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 30
    }
    {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-04.mp4",
      "title": "Outside Turn Pattern 4",
      "description": "Outside Turn Pattern 4",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 31
    }
    {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-04.mp4",
      "title": "Outside Turn Pattern 4",
      "description": "Outside Turn Pattern 4",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 32
    }
    {
      "url": "https://github.com/alanchu9222/salsa_collection/raw/master/outside-turn/2019-09-05.mp4",
      "title": "Outside Turn Pattern 5",
      "description": "Outside Turn Pattern 5",
      "category": "OUTSIDE TURNS",
      "userId": "108679154753113632797",
      "id": 33
    }
  

```

# Uploading a file to Mongo with Multer
[Uploading with Multer](https://code.tutsplus.com/tutorials/file-upload-with-multer-in-node--cms-32088)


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

* Create the form in index.ejs
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <link
      rel="stylesheet"
      href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css"
      integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm"
      crossorigin="anonymous"
    />
    <title>Mongo file Uploads</title>
  </head>
  <body>
    <div class="container">
      <div class="row">
        <div class="col-md-6 m-auto">
          <h1 class="text-center display-4 my-4">Mongo file uploads</h1>
          <form action="/upload" method="POST" enctype="multipart/form-data">
            <div class="custom-file mb-3">
                <input type="file" name="file" id="file" class="custom-file-input">
                <label for="file" class="custom-file-label">
                    Choose file
                </label>
                <input type="submit" value="Submit" class="btn btn-primary btn-block">
            </div>
        </form>
        </div>
      </div>
    </div>
    <script
      src="https://code.jquery.com/jquery-3.2.1.slim.min.js"
      integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN"
      crossorigin="anonymous"
    ></script>
    <script
      src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.12.9/umd/popper.min.js"
      integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q"
      crossorigin="anonymous"
    ></script>
    <script
      src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/js/bootstrap.min.js"
      integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl"
      crossorigin="anonymous"
    ></script>
  </body>
</html>
```
* baseine code for app.js
```
const express = require('express');
const app = express();
app.set('view engine', 'ejs');
app.get("/", (req, res) => {
  res.render('index');
});
const port = 5000;
app.listen(port, () => {
  console.log(`Server started on port ${port}`);
});
```
* Setup for mongodb in app.js
```

```
