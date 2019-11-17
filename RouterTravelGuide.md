# Deployment to github pages
* [Issues deployiment to gh-pages](https://medium.com/@Dragonza/react-router-problem-with-gh-pages-c93a5e243819)
# Seven steps to port to Router
* Goal - two routes
1. main page shows navbar with cards
2. routed page shows navbar and place information (place/country)

### Step 1: npm install react-router-dom
### Step 2: Update App.js with boilerplate
* Wrap the App component in the BrowserRouter 
```
import { BrowserRouter } from "react-router-dom";
import { Redirect, Router, Route, Switch } from "react-router-dom";
```

```
      <BrowserRouter>
      <div className="app-main">
        <NavBar/>
        <Flash message={this.state.flashMessage} />

        <div className={this.props.firebase.isLoggedIn ? "show" : "hide"}>
          <Delete/>
          <Update/>  
          <TravelCards/>
          <Switch>
            <Route exact path="/travel-guide/show/:id" component = {TravelPlan} />
          </Switch>        
        </div>
      </div>
      </BrowserRouter>
```
### Step 3: Setup the code for Programmatic Navigation
* Create a custom history object
* Use the plain router instead of the BrowserRouter (BR-Uses Link to navigate to a URL, and has inbuilt history object)
* Create file: history.js in the src folder
```
import { createBrowserHistory } from "history";
export default createBrowserHistory();
```
* "history" is included with the npm installation of react-router-dom
* App.js
```
import history from "./history";
```
* Rewrite App.js with Router instead of Browser Router

```
  <Router history={history}>
      <div className="app-main">
        <NavBar/>
        <Flash message={this.state.flashMessage} />

        <div className={this.props.firebase.isLoggedIn ? "show" : "hide"}>
          <Delete/>
          <Update/>  
          <TravelCards/>
          <Switch>
            <Route exact path="/travel-guide/show/:id" component = {TravelPlan} />
          </Switch>        
        </div>
      </div>
  </Router>
```

### Step 4: Use Redirect to rename "/" to "/trips"
```
            <Switch>
              <Redirect exact from="/" to="/trips" />
              <Route exact path="/trips" component={TravelCards} />
              <Route exact path="/travel-guide/show/:id" component={TravelPlan}/>
            </Switch>
```
### Step 5: URL Based selection

* The calling component (url based selection) 
```
    history.push("/travel-guide/show/" + searchKey);
```
* The router has wildcard ":id"
```
            <Switch>
              <Redirect exact from="/" to="/trips" />
              <Route exact path="/trips" component={TravelCards} />
              <Route exact path="/travel-guide/show/:id" component={TravelPlan}/>
            </Switch>

```
* The triggered component detects a change in the props : "this.props.match.params.id"
```
  componentDidUpdate(prevProps) {
    if (prevProps.match.params.id !== this.props.match.params.id) {
      console.log("Reloading view for " + this.props.match.params.id);
      const place = this.props.match.params.id.split("-")[0];
      const country = this.props.match.params.id.split("-")[1];

      this.props.setPlaceSelected(place, country);
      this.props.loadDataLocal(place, country);

      if (
        !this.props.places.placesInLocalStore.includes(
          this.props.match.params.id
        )
      ) {
        this.props.loadDataExternal(place, country);
      }
    }
  }

```
### Step 6: Link based selection Example
```
  renderAdmin(video) {
    if (video.userId === this.props.currentUserId) {
      return (
        <div className="right floated content">
          <Link to={`/videos/edit/${video.id}`} className="ui button primary">
            Edit
          </Link>
          <Link to={`/videos/delete/${video.id}`} className="ui button negative">
            Delete
          </Link>
        </div>
      );
    }
  }
```
### Step 7: Thats all.
