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

* Using fat arrow function: data can be passed into the event handler via "event" where event.target === this
* Data is set up using the setAttribute function
* When 
```
clickHandler = event => {
  console.log(event.target.dataset.index);
};

/* Attach event handlers */
for (let i = 0; i < 9; i++) {
  cells[i].setAttribute("data-index", i);
  cells[i].addEventListener("click", clickHandler);
}

// console.log(element) shows the following.
<div class="box" data-index="7" style="border-left: solid; border-right: solid;"></div>
```
