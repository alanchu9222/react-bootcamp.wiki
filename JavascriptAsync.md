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
```

