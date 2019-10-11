# CSS - Grid System
# CSS Grid
* Responsive design example
```
<ul>
  <li>A</li>
  <li>B</li>
  <li>C</li>
  <li>D</li>
  <li>E</li>
  <li>F</li>
</ul>

<div class="info">Resize this panel to see grids respond</div>
```
```
body {
  padding: 20px;
  font-family: Helvetica;
  background-color: #20262e;
}

ul {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  grid-gap: 10px;
}

li {
  background-color: #fff;
  border-radius: 3px;
  padding: 20px;
  font-size: 14px;
}

.info {
  text-align: center;
  font-size: 13px;
  padding-top: 20px;
  color: #fff;
}
```
* [Responsive Grid](https://jsfiddle.net/boilerplate/responsive-css-grid)

* [Quick CSS Grid Tutorial](https://www.freecodecamp.org/news/learn-css-grid-in-5-minutes-f582e87b1228/)


# Semantic UI - Grid System
* Each row has max width of twenty
```
    <div className="ui container grid">
      <div className="ui row">
        <div className="column eight wide">
          <SongList />
        </div>
      </div>
    </div>
```
# Bootstrap4 - Grid System
# Material UI - Grid System