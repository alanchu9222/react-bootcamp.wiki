* Default font size: 1rem = 16px (default html font size)
* To change 1rem size: redefine the font size for html tag
* 1em refers to the font size of the parent element
* Viewport height/width: VH/VW
```
  &-branding,
  &-nav {
    display: flex;
    flex-flow: column wrap;
    align-items: center;
    justify-content: center;
    float: left;
    width: 50%;
    height: 100vh;
    overflow: hidden;
  }
```


## Commonly used Patterns
### Media selector
```
@media only screen and (max-width: 700px) {

}

```
### Disable select
```
.disable-select {
  user-select: none; /* supported by Chrome and Opera */
  -webkit-user-select: none; /* Safari */
  -khtml-user-select: none; /* Konqueror HTML */
  -moz-user-select: none; /* Firefox */
  -ms-user-select: none; /* Internet Explorer/Edge */
}

```
### box-sizing: Set the box size to include the borders.
```
* {
    box-sizing:border-box;
}
```
### Disable scrollbars on the home page
* CSS
```
#home{
overflow: hidden;
}
```
* Html
```
    <main id="home">
      <div class="icons">
        <a href="#"> <i class="fab fa-twitter fa-2x"></i></a>
        <a href="#"> <i class="fab fa-facebook fa-2x"></i></a>
        <a href="#"> <i class="fab fa-linkedin fa-2x"></i></a>
        <a href="#">
          <i class="fab fa-github fa-2x"></i>
        </a>
      </div>
    </main>

```
* The overflow property specifies whether to clip the content or to add scrollbars when the content of an element is too big to fit in the specified area. The overflow property has the following values:
1. visible - Default. The overflow is not clipped. The content renders outside the element's box
2. hidden - The overflow is clipped, and the rest of the content will be invisible
3. scroll - The overflow is clipped, and a scrollbar is added to see the rest of the content
4. auto - Similar to scroll, but it adds scrollbars only when necessary
### Make the text all Upper Case
```
text-transform(uppercase);
```
### Remove bullet point from line items
```
list-style:none;
```
### Remove underline on anchor tags
* text-decoration: none;
```
a {
  color: #fff;
  text-decoration: none;
}
```
### Navbar conventions
* z-index:2
* position:fixed

### Background Image
* Multiple images - the first one will be on top
```
background-image: url("../../media/examples/star.png"),
                  url("../../media/examples/lizard.png");
```
* Use transparent color-gradient screen as a filter for an image
```
background-image: linear-gradient(rgba(0, 0, 255, 0.5), rgba(255, 255, 0, 0.5)),
                  url("../../media/examples/lizard.png");
```
* Background attachment: fixed (the image will not scroll) or scroll (is default setting)
```
  background-image: url("img_tree.gif");
  min-height: 500px;
  background-attachment: fixed;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
```
### Transitions
* transition all 0.5s ease-out
* all means the rule applies to both background and padding (all properties specified for the particular scope)
* ease means fast-slow-fast
* ease-out means fast-fast-slow
* ease-in means slow-slow-fast
* Note: alternatives to ease are linear and step
```
div {
  transition: all 0.5s ease;
  background: red;
  padding: 10px;
}
div:hover {
  background: green;
  padding: 20px;
}
```
### Transform
* rotate, skew, scale
```
div.a {
  transform: rotate(20deg);
}
div.b {
  transform: skewY(20deg);
}
div.c {
  transform: scaleY(1.5);
}
```
### Animation
* animation: 3s infinite alternate slidein;
* The p tag has 3s animation that uses the "slidein" animation
* The animation will repeat indefinitely: "infinite"
* The animation "alternate": will run start-end, end-start, start-end
```
p {
  animation: 3s infinite alternate slidein;
}
```
* The slidein animation is defined as follows: from and to means there are only two frames.
```
@keyframes slidein {
  from {
    margin-left: 100%;
    width: 300%; 
  }

  to {
    margin-left: 0%;
    width: 100%;
  }
}
```
* The slidein can have additional frames in between, specify the % duration inside the animation. e.g.
```
75% {
  font-size: 300%;
  margin-left: 25%;
  width: 150%;
}
```
* Multiple animation effects can be applied on the same element: example below.
```
animation-name: fadeInOut, moveLeft300px, bounce;
animation-duration: 2.5s, 5s, 1s;
animation-iteration-count: 2, 1, 5;
```
* Add event listener to animation
```
var element = document.getElementById("watchme");
element.addEventListener("animationstart", listener, false);
element.addEventListener("animationend", listener, false);
element.addEventListener("animationiteration", listener, false);
element.className = "slidein";
```
### nth child in a hamburger menu
* The hamburger menu is a stack of three divs in a div container
* Note: the nth-child starts with a value of 1 
* Note: To make line two disappear, opacity = 0;
* Note to morph three bars into an X: each bars can be transformed with rotate and translate.
```
    .btn-line {
      // Line 1 - Rotate
      &:nth-child(1) {
        transform: rotate(45deg) translate(5px, 5px);
      }
      // Line 2 - Hide
      &:nth-child(2) {
        opacity: 0;
      }
      // Line 3 - Rotate
      &:nth-child(3) {
        transform: rotate(-45deg) translate(7px, -6px);
      }
    }
```

### Browser prefixes
* Android/Safari/iOS/Chrome: -webkit-
* Firefox: -moz-
* Internet Explorer: -ms-
* Opera: -o-
### Pseudo element: after
* Html
```
<p class="exciting-text">Contributing to MDN is easy and fun.</p>
```
* CSS
```
.exciting-text::after {
  content: " <- EXCITING!"; 
  color: green;
}
```
* The html has additional content added " <- EXCITING "
* The styling for this content is Green
* Example below: A background image with a transparent overlay above it is added on the condition that the control Flag $show-home-image is true
```
@mixin background {
  @if $show-home-image {
    &#bg-img {
      background: $home-image;
      background-attachment: fixed;
      background-size: cover;
      &:after {
        content:'';
        z-index: -1;
        position: absolute;
        top: 0;
        right: 0;
        width: 100%;
        height: 100%;
        background: rgba($primary-color, $background-opacity);
      }
    }
  }
}

```
## Flexbox
### Flex Container
* display: flex (specify flexbox as the mode of display)
* flex-direction: row (default), row-reverse, column, column-reverse
* flex-wrap: wrap (default), nowrap
* Note: wrap will over flow to the next row, nowrap will shrink everything to fit in the same row
* align-items: stretch(default), flex-start, flex-end, center
* Note: align-items in the cross axis (if flex direction is row, cross axis is Y)
* justify-content: flex-start(default), flex-end, center, space-around, space-between, space-evenly
* Note: justify-content aligns items in the flex-direction.(Main Axis)
* Note: space-between takes all the space from the end and divides evenly with all the items
* flex-flow is a shorthand for both flex-direction and flex-wrap properties. It sets the direction of flex items and whether they wrap in a single statement.
* Example:
```
      .box {
        display: flex;
        flex-flow: row wrap;
      }
```

```
/* Positional alignment */
justify-content: center;     /* Pack items around the center */
justify-content: start;      /* Pack items from the start */
justify-content: end;        /* Pack items from the end */
justify-content: flex-start; /* Pack flex items from the start */
justify-content: flex-end;   /* Pack flex items from the end */
justify-content: left;       /* Pack items from the left */
justify-content: right;      /* Pack items from the right */
```
### Flex Item
* flex-basis: auto (default) --- Note: flex-basis one of the three settings for flex
* Example:
```
flex: 0 1 auto
```
* Above example flex: flex-grow flex-shrink flex-basis
* By default flex-basis=auto means the starting value is the value specified as width/height of the element
* flex-grow and flex-shrink is used to specify the proportion of change in relation to other elements in the same flex container 
* Shorthand for flex items: initial, auto, none, <number>
* flex: initial means:  flex: 0 1 auto - items will not grow more than flex-basis size
* flex: auto means:  flex: 1 1 auto - items grow and shrink as required
* flex: none means:  flex: 0 0 auto - items cannot grow or shrink
* flex: <number> means: flex <num> <num> auto - items will shrink and grow based on given proportion

### Example Flexbox CSS
```
      .box {
        display: flex;
      }

      .one {
        flex: 1 1 auto;
      }

      .two {
        flex: 1 1 auto;
      }

      .three {
        flex: 1 1 auto;
```
### Example Flexbox HTML
```
      <div class="box">
        <div class="one">One</div>
        <div class="two">Two</div>
        <div class="three">Three</div>
      </div>
```
## Display: block, inline, inline-block
* [Display Block/Inline-Block](https://www.w3schools.com/css/tryit.asp?filename=trycss_inline-block_span1)
* display: block; Forces a new line after the block
* display: inline; Does not force a new line after the block. Does not allow the height and width to be specified.
* display: inline-block; Does not force a new line after the block. Allows the height and width to be specified.
* SPAN is the same as INLINE

## Position: Fixed, Absolute, Relative, Static
* position: Fixed - is relative to the viewport. It will stay fixed, regardless of the position of the web page. Acts as anchor to the child.
* position:relative - is relative to the adjacent element. Acts as anchor to the child. Cannot overlap other components.
* position:absolute - is relative to web-page. Acts as anchor to the child. Can overlap other components.
* position: static - cannot be positioned manually. Strictly follows the flow on the page. Acts as anchor to the child. Cannot overlap other components.
* [Position Reference](https://www.w3schools.com/cssref/tryit.asp?filename=trycss_position2)

## 3d Translation
### Make a panel slide from the top of the screen
```
  &-nav {
    margin: 0;
    padding: 0;
    background: darken($primary-color, 5);
    transform: translate3d(0, -100%, 0);
    @include easeOut;

    &.show {
      // Slide in from top
      transform: translate3d(0, 0, 0);
    }
  }
```
* Note: Initial position is x=0, y=-100%, z=0;
* Note: Final position is x=0, y=0, z=0;
### Grid vs Flexbox
* Grid is 2D, FlexBox is 1D
* Flexbox is older and more widely used.
* Grid dimensions driven by the layout. Flexbox dimensions driven by the content,
*[Reference](https://www.webdesignerdepot.com/2018/09/grid-vs-flexbox-which-should-you-choose/)
* Notes on Grid:
* html
```
<div class=”wrapper”>  
<div class=”item”>1</div>  
<div class=”item”>2</div>  
<div class=”item”>3</div>  
<div class=”item”>4</div>  
<div class=”item”>5</div>  
<div class=”item”>6</div>
</div>
```
* CSS
```
.wrapper {
    display: grid;
    grid-template-columns: 10rem 10rem 10rem;
}
```
* CSS with grid gap
```
.wrapper {  display: grid;  
grid-template-columns: 10rem 10rem 10rem;  
grid-gap: 1rem;}
```
* Above can be simplified with repeat() feature
```
grid-template-columns: repeat(3, 10rem);
```
* Or use Fractional Units to represent proportional fraction per row.
```
grid-template-columns: 1fr 1fr 1fr;
```
* An item can span multiple columns
```
.item5 {  grid-column: span 2;}
```
* [Refer to this guide](https://www.freecodecamp.org/news/a-beginners-guide-to-css-grid-3889612c4b35/)
* Example below.
```
.about-info {
  display: grid;
  grid-gap: 30px;
  grid-template-areas:
    'bioimage bio bio'
    'job1 job2 job3';
  grid-template-columns: repeat(3, 1fr);

  .bio-image {
    grid-area: bioimage;
    margin: auto;
    border-radius: 50%;
    border: $secondary-color 3px solid;
  }

  .bio {
    grid-area: bio;
    font-size: 1.5rem;
  }

  .job-1 {
    grid-area: job1;
  }

  .job-2 {
    grid-area: job2;
  }

  .job-3 {
    grid-area: job3;
  }

  .job {
    background: lighten($primary-color, 5);
    padding: 0.5rem;
    border-bottom: $secondary-color 5px solid;
  }
}

```
* Grid setup from above example for desktop
```
  display: grid;
  grid-gap: 30px;
  grid-template-areas:
    "bioimage bio bio"
    "job1 job2 job3";
  grid-template-columns: repeat(3, 1fr);
```
* Note: Two rows, the first row has content that occupy 2 columns. The class BIO occupies two columns.
* Note: The grid is declared as having three columns.

* Example from above for mobile device layout
```
  .about-info {
    grid-template-areas:
      "bioimage"
      "bio"
      "job1"
      "job2"
      "job3";

    grid-template-columns: 1fr;
  }
```
* When grid-template-areas are not specified, all the blocks within the class will be dropped into the grid in sequence
* E.g.
```
.projects {
  display: grid;
  grid-gap: 0.7rem;
  grid-template-columns: repeat(3, 1fr);
}
```
```
    <div class="projects">
      <div class="item">
         ...
      </div>
      <div class="item">
         ...
      </div>
      <div class="item">
         ...
      </div>
    </div>

```
### Border radius
* The 100px number represents the radius of the rounded border of the element 
```
#example1 {
  border: 2px solid red;
  padding: 10px;
  border-radius: 100px;
}
```
### CSS Background
*   background-image: url(image1.gif), url(image2.gif);
```
image one is placed on top of image2
```
* background-size: cover
```
To cover the entire scope
```
* background-repeat: no-repeat;
```
By default the background image will repeat
```
* background-origin: content-box;  
```
By default the background-image will start from the top left corner of the "BODY"
```
*   background-clip: padding-box;
```
By default the border image is overlapping 
on the background: to enclose the background 
with the border image, use background-clip.
```
### Text Shadow
*   text-shadow: 2px 2px 5px green;
```
5px green is the blur radius - nice fuzzy coloured effect instead of solid black shadow
```
*   box-shadow: 10px 10px 5px grey;
```
5px grey is the blur radius - nice fuzzy coloured effect instead of solid black shadow
```
### 2D Transform
* transform: translate(100px,100px)
* transform: rotate(45deg)
* transform: scale(0.5,2)

### Transitions
* transition width 2s
```
specify explicitly what attribute the transition will apply to.
```
* transition-timing-function: ease-in-out;
```
ease-in: slow at the beginning, fast/abrupt at the end
ease-out: fast/abrupt at the beginning, slow at the end
```
*   transition-delay: 0.5s;
```
Transition begins after 0,5 seconds
```
* transition: background 2s, transform 2s;
```
div {
  width: 100px;
  height: 100px;
  background: red;
  transition: background 2s, transform 2s;
}

div:hover {
  background: blue;
  transform: rotate(180deg);
}

```
* transition: width 2s ease-in-out 0.5s;
```
timing-function: ease-in-out
delay: 0.5s
```
### Animation
* @keyframes
```
div {
  width: 100px;
  height: 100px;
  background-color: red;
  animation-name:example;
  animation-duration:2s;
}
@keyframes example{
from {background-color:red;}
to {background-color:blue;}
}
```
* Setting keyframes 0%, 25%, 50%, 75%, 100%
```
@keyframes example {
0% {background-color:red; left:0px;top:0px}
25% {background-color:blue; left:0px;top:200px}
50% {background-color:green; left:200px;top:200px}
75% {background-color:yellow; left:200px;top:0px}
100% {background-color:red; left:0px;top:0px}
}
```
*  animation-iteration-count:infinite;
*  animation-direction: alternate;  
*  animation-timing-function: ease-in-out;