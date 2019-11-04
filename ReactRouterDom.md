## Grider 254 
## Intentional vs Programmatic Navigation
* App.js (Intentional Navigation)
```
    <div className="ui container">
      <BrowserRouter>
        <div>
          <Header />
          <Route path="/" exact component={StreamList} />
          <Route path="/streams/new" exact component={StreamCreate} />
          <Route path="/streams/edit" exact component={StreamEdit} />
          <Route path="/streams/delete" exact component={StreamDelete} />
          <Route path="/streams" exact component={StreamShow} />
        </div>
      </BrowserRouter>
    </div>
```
* StreamList.js (<Link to={}> Component routes the Navigation based on User Events)
```
  renderAdmin(stream) {
    if (stream.userId === this.props.currentUserId) {
      return (
        <div className="right floated content">
          <Link to={`/streams/edit/${stream.id}`} className="ui button primary">
            Edit
          </Link>
          <Link
            to={`/streams/delete/${stream.id}`}
            className="ui button negative">
            Delete
          </Link>
        </div>
      );
    }
  }
```
* Use case example: 
1. User submits a form. 
2. Action Creator makes a POST Request. 
3. A POST response is received. 
4. The Application (optionally) shows an error message. 
5. The Application Navigates to the Main Page (list all records)
* Note. Step 5 is Programmatic Navigation
### The History component in the react-router-dom is used for Programmatic Navigation
![Browser Router](https://raw.githubusercontent.com/alanchu9222/react-bootcamp/master/browser-router.png)
![Browser Router](https://github.com/alanchu9222/react-bootcamp/raw/master/image_repo/browser-router.png)

* Grider 257: Replace the BrowserRouter with the Router Component - and maintain Browser History separately
* App.js
```
import history from "../history";

const App = () => {
  return (
    <div className="ui container">
      <Router history={history}>
        <div>
          <Header />
          <Route path="/" exact component={StreamList} />
          <Route path="/streams/new" exact component={StreamCreate} />
          <Route path="/streams/edit" exact component={StreamEdit} />
          <Route path="/streams/delete" exact component={StreamDelete} />
          <Route path="/streams" exact component={StreamShow} />
        </div>
      </Router>
    </div>
  );
```
* history.js
```
import { createBrowserHistory } from "history";
export default createBrowserHistory();
```
* Example to Navigate programmatically in an Action Creator
```
import history from "../history";

export const createStream = formValues => async (dispatch, getState) => {
  const { userId } = getState().auth;
  const response = await streams.post("/streams", { ...formValues, userId });
  dispatch({ type: CREATE_STREAM, payload: response.data });
  history.push("/");
};

```
* Above is how to accomplish "Step 5" in the example scenario

## Grider 260 - Url Based Selection (vs Reducer Based Selection)
* Example:  the record being edited has id:12345
* The Router navigates the user to the page /streams/edit/12345
* The benefits of URL based Selection

## Grider 284 - Pitfall when using React Router
* When using the pattern below, the case of StreamCreate is recognized as the same route as StreamShow since /streams/:id means /streams/*
* The router will render /streams/new then render /streams/:id (with id = "new")

```
    <div className="ui container">
      <Router history={history}>
        <div>
          <Header />
          <Route path="/" exact component={StreamList} />
          <Route path="/streams/new" exact component={StreamCreate} />
          <Route path="/streams/edit/:id" exact component={StreamEdit} />
          <Route path="/streams/delete/:id" exact component={StreamDelete} />
          <Route path="/streams/:id" exact component={StreamShow} />
        </div>
      </Router>
    </div>
```
* To ensure that the router only selects First option that passes the selection criteria
```
import { Router, Route, Switch } from "react-router-dom";
...
...
...
          <Switch>
            <Route path="/" exact component={StreamList} />
            <Route path="/streams/new" exact component={StreamCreate} />
            <Route path="/streams/edit/:id" exact component={StreamEdit} />
            <Route path="/streams/delete/:id" exact component={StreamDelete} />
            <Route path="/streams/:id" exact component={StreamShow} />
          </Switch>

```