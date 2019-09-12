ES 2017

* [Async/Await](https://medium.com/@_bengarrison/javascript-es8-introducing-async-await-functions-7a471ec7de8a)
* [Example](https://blog.tylerbuchea.com/super-simple-redux-thunk-example/)
```
export const getRepos = username => async dispatch => {
  try {
    const url = `https://api.github.com/users/${username}/repos?sort=updated`;
    const response = await fetch(url)
    const responseBody = await response.json();
    dispatch(addRepos(responseBody));
  } catch (error) {
    console.error(error);
    dispatch(clearRepos());
  }
}
```

