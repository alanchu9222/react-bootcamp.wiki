* Chrome Console
[CTRL][SHIFT] [J]

* Redux Chrome Extension - No Store Found
Modify the store from setting below
```
const store = createStore(rootReducer,initialState,applyMiddleware(...middleware))
```
Modify to the following
```
const store = createStore(
rootReducer,
initialState,
compose(applyMiddleware(...middleware),window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__())
)
```
* Redux Chrome Extension - Where is the state information: Right handside panel - select STATE tab

* React Chrome Extension