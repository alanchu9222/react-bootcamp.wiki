* Async-Await [async/await](https://javascript.info/async-await)

* Fetch [Fetch Reference](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
```
fetch('http://example.com/movies.json')
  .then(function(response) {
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
  });
```
* HOC - Higher Order Component [A function that takes a component, and returns another component](https://reactjs.org/docs/higher-order-components.html)

* Promise - has the following structure: .action(arg0, {options}).then(callback).catch(callback)
```
.connect(db,{ useNewUrlParser: true,  useUnifiedTopology: true  })
.then(()=>{console.log("mongo db connected")})
.catch(err=>console.log(err))
```