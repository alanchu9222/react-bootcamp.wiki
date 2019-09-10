## Testing with POST Man
1. Download and install [PostMan](https://www.getpostman.com/downloads/)   
2. Check that the API server/router is working: GET: http://localhost:5000/api/items - Expect: Status: 200 OK
3. Check that mongoose is connected: mongodb connected on the terminal
4. Using chrome browser: GET: http://localhost:5000/api/items gets Empty Array (or a JSON if the API is serving up data) 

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
 