### Async/Defer
* [Async/Defer](https://flaviocopes.com/javascript-async-defer/)
### General Notes
* The following example: "#!" does nothing. Note: Href cannot be blank or else it will be rendered as normal text instead of <a></a> format
```
<a href="#!">Heres some text</a>
``` 

* Event handler that adds content to the html page
```
function listener(event) {
  var l = document.createElement("li");
  switch(event.type) {
    case "animationstart":
      l.innerHTML = "Started: elapsed time is " + event.elapsedTime;
      break;
    case "animationend":
      l.innerHTML = "Ended: elapsed time is " + event.elapsedTime;
      break;
    case "animationiteration":
      l.innerHTML = "New loop started at time " + event.elapsedTime;
      break;
  }
  document.getElementById("output").appendChild(l);
}
```
* html for above
```
<ul id="output">
</ul>
```

### Header, main, footer
```
<body>
<header></header>
<main></main>
<footer></footer>
</body>
```
* Header: navbar
* Main: main content of the web app
* Footer: author, copyright info, sitemap, contact info, related docs