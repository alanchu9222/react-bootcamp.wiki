* Map the name of form elements to the state of a React Component
* Can use the same event handler for multiple inputs
```
  onChange = e => {
    this.setState({ [e.target.name]: e.target.value });
  };

```

* Passing id to a clickHandler

```
            {items.map(({ id, name }) => (
                  <Button
                    className="remove-btn"
                    onClick={this.onDeleteClick.bind(this,id)}
                  >
                    &times;
                  </Button>
            ))}
```