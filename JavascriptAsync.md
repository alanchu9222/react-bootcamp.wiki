# setTimeout
```
setTimeout(a,b,c)

a = callback function
b = number of milliseconds
c = a list of parameters for values passed into the callback

I.e. 

a = (c)=>{ // the callback function }
```
# Callback Hell
* Is when an asynchronous calls are nested. An asynchronous call, calls another upon completion and this patterns happens in a chain. 
1. Difficult to read
2. Difficult to debug
3. Difficult to maintain

# Solving the callback Hell
* Promise: Pending -> Resolved (Fulfilled or Rejected)
* BY defining each call back function as a promise, the nested callbacks can be broken down into stages
1. Easy to read and maintain

* Note Terminology: create promises, consume promises

## Example callback production and consumption
* Produce
```
        const doThing2 = (str) => {
            console.log(str)
            return new Promise((resolve, reject) => {
                console.log("doing thing2");
                setTimeout(() => { resolve("done thing2") }, 1000);
            })
        }
        const doThing1 = (str) => {
            console.log(str)
            return new Promise((resolve, reject) => {
                console.log("doing thing1");
                setTimeout(() => { resolve("done thing1") }, 1000);
            })
        }
```
* Consume (ES6)
```
        doThing1().then(doThing2).catch((err)=>{console.log(err)}
```
### Async Await (ES8)
* Produce
```
```
* Consume
```
        async function asyncAwait() {
            result1 = await doThing1();
            result2 = await doThing2(result1);
            result3 = await doThing3(result2);
            result4 = await doThing4(result3);
            result5 = await doThing5(result4);
            return "all done";
        }
        asyncAwait().then((retval)=>console.log(`the message from async processes is ${retval}`));
```
* Note: **The .then() argument is a callback function.**
* Note: The .then() argument is not a function. e.g. console.log("blablabla");
* Note: The console.log() function looks a lot better with template pattern `${retval}` 
* Note: Compared to old method console.log("the message from async processes is"+retval);

# What is AJAX
* A-synchronous J-avascript [A]nd [X]ml
* XMLhttprequest vs Fetch interface vs Axios -> Web APIs
### Fetch
```
        function getWeather(woeid) {
            console.log(woeid);
            fetch(`https://cors-anywhere.herokuapp.com/https://www.metaweather.com/api/location/${woeid}/`)
                .then((retval) => { return retval.json() })
                .then((retval) => {
                    const today = retval.consolidated_weather[0];
                    console.log(`Temperatures in ${retval.title} stay between ${today.min_temp.toFixed(2)} and ${today.max_temp.toFixed(2)}`)
                })
                .catch((err) => { console.log(err) });
        }
        getWeather(2487956);
        getWeather(44418);     
```
* Note: retval.json()
* json is an asynch operation that takes time. It is a promise.
### Cross Origin Resource Sharing (CORS)
```
Access to fetch at 'https://www.metaweather.com/api/location/2487956/' from origin 
'null' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' 
header is present on the requested resource. If an opaque response serves 
your needs, set the request's mode to 'no-cors' to fetch the resource with 
CORS disabled.
```

* If our app is hosted under a certain domain (e.g. domain1.com), and it tries to make a request to an API that lives under a different domain (e.g. domain2.com), then the browser's same-origin policy kicks in and blocks the request.
* CORS is a feature that allows domain2.com to tell the browser that it's cool for domain1.com to make requests to it, by sending certain HTTP headers.
* https://crossorigin.me/<url>
* https://cors-anywhere.herokuapp.com
* [CORS](https://medium.com/@dtkatz/3-ways-to-fix-the-cors-error-and-how-access-control-allow-origin-works-d97d55946d9)

# AJAX with Async-Await
```
        async function getWeatherAW(woeid) {
            try {
                const retval = await fetch(`https://cors-anywhere.herokuapp.com/
                https://www.metaweather.com/api/location/${woeid}/`)
                const data = await retval.json();
                const today = data.consolidated_weather[0];
                console.log(`Temperatures in ${data.title} stay 
                between ${today.min_temp.toFixed(2)} and ${today.max_temp.toFixed(2)}`);
                return data;
            }
            catch (error) {
                console.log(error);
            }
        }

        getWeatherAW(2487956);
        getWeatherAW(44418).then((data)=>{
             console.log(data);
        });

```
### An Async Function always returns a Promise
* Note: that the call to the async function can retrieve the data with a then() statement.
* Note: The async function has a return statement to return a result.  
### Remember this terminology: the async function returns a promise.