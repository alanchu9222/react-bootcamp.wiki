* Reference: UDEMY Colt Steele Bootcamp #176 - Select Manipulate Workflow
* document.querySelector;
```
var h1 = document.querySelector("h1")
var boxes = document.querySelectorAll(".box");
var oneBox = document.querySelector(".box");
```
* Case 1: variable
* Case 2: array
* Case 3: variable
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
### Very Useful Pattern for Event Handlers - fat arrow not the best way - read below.
* Using fat arrow function: data can be passed into the event handler via "event" where event.target === this
* Data is set up using the setAttribute function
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
### Alternative way: use anonymous function to pass data
```
myHandler = (event, i) => {
  console.log(i);
};

/* Attach event handlers */
for (let i = 0; i < 9; i++) {
   cells[i].addEventListener("click", event => {
    myHandler(event, i);
  });
}
```
### Binding a fat arrow function manually will never work
```
thisHandler = event => {
  console.log(this.dataset.index);
};

/* Attach event handlers */
for (let i = 0; i < 9; i++) {
  cells[i].setAttribute("data-index", i);
  cells[i].addEventListener("click", thisHandler.bind(cells[i]));
}
```
* REASON: The fat arrow function THIS keyword is LEXICALLY BOUND TO THE SCOPE where it was first declared (in this case it is bound to "Window")
* It is not possible to reassign thisHandler to cells[i] - due to rules setup in ES6
* [Fat arrow cannot be manually rebound](https://stackoverflow.com/questions/33308121/can-you-bind-arrow-functions)
### Binding a normal function will work just fine (not even required as binding is automatically setup based on context)
```
oldHandler = function() {
  console.log(this.dataset.index);
};

/* Attach event handlers */
for (let i = 0; i < 9; i++) {
  cells[i].setAttribute("data-index", i);
  cells[i].addEventListener("click", oldHandler);
}
```
