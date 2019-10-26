## Testing Stitch Services
* Get the URLs for HTTP services
1. https://webhooks.mongodb-stitch.com/api/client/v2.0/app/app1-mukhm/service/http/incoming_webhook/salsa-get?id=30
2. https://webhooks.mongodb-stitch.com/api/client/v2.0/app/app1-mukhm/service/http/incoming_webhook/salsa-post
3. https://webhooks.mongodb-stitch.com/api/client/v2.0/app/app1-mukhm/service/http/incoming_webhook/salsa-put?id=30
4. https://webhooks.mongodb-stitch.com/api/client/v2.0/app/app1-mukhm/service/http/incoming_webhook/salsa-delete?id=30
5. https://webhooks.mongodb-stitch.com/api/client/v2.0/app/app1-mukhm/service/http/incoming_webhook/salsa-get-all
## POST man
* Download and install [PostMan](https://www.getpostman.com/downloads/)   
* Launch postman app
* Options : [+] to open a new postman window
* Tabs [+] to add a new tab
* Each tab has Top Section: Request and bottom Section: Response

## Testing - DELETE Request
1. Request type: DELETE
2. Apply the object ID at the end of the URL:
* http://localhost:5000/api/items/5d772ffda9a99542e4420a5d
3. Submit. Expect response: Success= True
4. Login to the Mongo Atlas - Clusters:Collections: to view database contents

## Testing - POST Request
1. Request type: POST
2. Add Header Item: KEY = Content-Type VALUE = application/Json
3. Body:
* Raw
```
{
"name":"milk"
}
```
4. Send the POST message. Expected response: 200 OK and 
 * Select Params to see the response (other options may cause response to be not visible)
```
{
    "_id": "5d772454343858193c5ccd49",
    "name": "Milk",
    "date": "2019-09-10T04:19:32.252Z",
    "__v": 0
}
```
5. Login to the Mongo Atlas - Clusters:Collections: to view database contents

## Testing MongoDB - minimal Express program for connecting to Atlas DB
* Clusters - Collections - Check that the Database is present - Select collection and look for the documents
* [Setting up GOORM IDE with Atlas DB](https://www.youtube.com/watch?v=iJtOoeM_fS8&t=973s)

## Testing - GET Request
1. Check that the API server/router is working: GET: http://localhost:5000/api/items - Expect: Status: 200 OK
2. Check that mongoose is connected: mongodb connected on the terminal
3. Using chrome browser: GET: http://localhost:5000/api/items gets Empty Array (or a JSON if the API is serving up data) 

## Testing - PUT Request
* User is supposed to pass a full payload to a PUT request irrespective of how many data your are updating. But it is not hardcore rule as it all depends upon implementation of API. 
* [Refer Postman Tutorial](http://makeseleniumeasy.com/2019/01/20/api-testing-tutorial-part-20-sending-put-request-in-postman/)
