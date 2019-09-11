
* Passing id in a clickHandler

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