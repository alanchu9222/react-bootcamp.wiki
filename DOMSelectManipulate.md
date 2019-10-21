* Reference: UDEMY Colt Steele Bootcamp #176 - Select Manipulate Workflow
* document.querySelector;
```
var h1 = document.querySelector("h1")
var boxes = document.querySelectorAll(".box");
var oneBox = document.querySelector(".box");
```
* To manipulate the DOM object
```
h1.style.color="pink"
var boxes = document.querySelectorAll(".box");
console.log(boxes[0].style);
console.log(boxes[0].innerHTML);
```
* To convert a set of values from the DOM into an array
```
var boxes = document.querySelectorAll(".box");
var state = [...boxes].map(box => {
  return box.innerHTML;
});
console.log(state);
```
* Reference: UDEMY Colt Steele Bootcamp #186 - Handling DOM Events
* Reference: UDEMY Jonas S Javascript #48 - Handling DOM Events

