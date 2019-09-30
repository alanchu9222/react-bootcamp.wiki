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

