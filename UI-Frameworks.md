# UI Frameworks
## Materialize UI - with React
[Setting up materialize UI](http://fullstackhybrid.com/using-materializecss-with-reactjs/)

## Materialize UI - Form Select

**Official Documentation**
[Form Select](https://github.com/alanchu9222/react-bootcamp/wiki/UI-Frameworks) [Official documentation](https://materializecss.com/select.html)

**Initialisation**

```javascript
  documentLoadedEventHandler = () => {
    const elems = document.querySelectorAll("select");
    M.FormSelect.init(elems, {});
  };

  componentDidMount() {
    document.addEventListener(
      "DOMContentLoaded",
      this.documentLoadedEventHandler
    );
  }
```

**Event handler**
```javascript
<div className="b1 input-field col s12">
        <select
          id="countrySelect"
          className="browser-default"
          onChange={this.onSelectChange}
        >
          <option value="" disabled selected>
            Select Country
          </option> 
          <option value="1">Option 1</option> 
          <option value="2">Option 2</option> 
          <option value="3">Option 3</option> 
        </select> 
      </div>
```

**Setting the Value**
**Options**

[Form Select](https://github.com/alanchu9222/react-bootcamp/wiki/UI-Frameworks)
[Form Select](https://github.com/alanchu9222/react-bootcamp/wiki/UI-Frameworks)

** Semantic UI

** Bootstrap UI