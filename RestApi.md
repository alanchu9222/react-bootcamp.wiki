### Rest Interface

| Action           | Method | Route        |Response - OK    |Response - Not OK |
|------------------|--------|--------------|-----------------|------------------|
| List all records | GET    | /streams     | 200 - success   | 500 - server err |
| Get one record   | GET    | /streams/:id | 200 - success   | 500 - server err |
| Create record    | POST   | /streams     | 201 - created   | 500 - server err |
| Update record    | PUT    | /streams/:id | 204 - no content| 500 - server err |
| Delete record    | DELETE | /streams/:id | 204 - no content| 500 - server err |

* [Testing with PostMan](https://www.c-sharpcorner.com/article/getting-started-with-api-testing-utilities-json-server-and-postman/)
* [Response codes](https://www.sitepoint.com/deploy-rest-api-in-30-mins-mlab-heroku/)
* [MongoDB stitch response codes](https://docs.mongodb.com/stitch/services/webhook-requests-and-responses/)