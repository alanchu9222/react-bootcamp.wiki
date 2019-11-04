# Seven steps to port to Router
* Goal - two routes
1. main page shows navbar with cards
2. routed page shows navbar and place information (place/country)

### Step 1: npm install react-router-dom
### Step 2: Update App.js with boilerplate
* Wrap the App component in the BrowserRouter 
```
import { BrowserRouter } from "react-router-dom";
import { Router, Route, Switch } from "react-router-dom";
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

### Step 4: npm install react-router-dom
### Step 5: npm install react-router-dom
### Step 6: npm install react-router-dom
### Step 7: npm install react-router-dom
