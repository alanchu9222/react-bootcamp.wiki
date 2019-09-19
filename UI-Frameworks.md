# UI Frameworks
## Material UI
* [Getting started](https://material-ui.com/getting-started/installation/)
* Material UI [Select](https://www.js-tutorials.com/react-js/react-select-example-using-material-ui/)
* Material UI [Themes](https://blog.bam.tech/developper-news/get-the-best-of-your-react-app-design-by-using-material-ui-theme) 
* @material-ui/styles
* @material-ui/core
* Themes [MuiThemeProvider](https://material-ui.com/guides/migration-v0x/) [Themes](https://material-ui.com/customization/theming/) [Default Theme](https://material-ui.com/customization/default-theme/) [YouTube Tutorial](https://youtu.be/yRM-beLeUT8)
* [Good Tutorial on Themes 2019](https://medium.com/sipios/use-styled-components-with-material-ui-react-e0759f9a15ce)
* Material UI - export data
```
export function getCountry() {
    return [
  {name: 'Afghanistan', code: 'AF'},{name: 'Åland Islands', code: 'AX'}]
  }
```
* Material UI - form select
```
import React from 'react';
import './App.css';
import { getCountry } from './dataservice';
import {
  Select,
  MenuItem,
} from '@material-ui/core';
// const data = [
//   {name: 'Afghanistan', code: 'AF'},{name: 'Åland Islands', code: 'AX'}]
export default class SimpleSelect extends React.Component {
  constructor(props) {
      super(props);
      this.state = {
      data: getCountry(),
      selected: 'AF'
     };

  }

  handleChange = event => {
    alert("user selected "+event.target.value)
    this.setState({ selected: event.target.value, name: event.target.name});
  };
  renderOptions() {
     return this.state.data.map((dt, i) => {
       return (
           <MenuItem
             className="mi"
             label="Select a country"
             value={dt.name}
             key={i} name={dt.name}>{dt.name}</MenuItem>
         
       );
     });
    }
    render() {
      console.log(this.state.selected);
      return (
         <div className="padd50">
           <Select className="width50" value={this.state.selected} onChange={this.handleChange}>
             {this.renderOptions()}
           </Select>
              <h3>Selected Country - {this.state.selected}</h3>
         </div>
      );
    }
}
.div-root {
  padding: 10px 50px;
}
.width50 {
  width:150px;
}
.mi {
  color: teal;

}
```
## Materialize UI - with React
* Materialize UI [Setting up](http://fullstackhybrid.com/using-materializecss-with-reactjs/)
* Materialize UI - [Form Select](https://materializecss.com/select.html)
* Materialize UI - Initialisation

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
* Materialize UI - Event handler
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


** Semantic UI

# Bootstrap UI
## Setup
* paste cdn link to the head
* paste three scripts references to the bottom of the body of the html file
## Bootstrap4 lingo for spacing
* ml-auto
```
Fill in the space on the left. I.e. Push the content to the right.
```
* mr-auto
```
Fill in the space on the right. I.e. Push the content to the left.
```
* mx-auto
```
Center the content horizontally.
```

* mr-sm-2 
```
This means margin right. For small device (tablet). Two spaces.
```
* my-2, my-lg-0 
```
This means margin for both top and bottom. For tiny device (smartphone). Two spaces. For large device (desktop). Two Spaces.
```

## Using the grid
* Create a grid with 6 column div 
* .container
* .row
* .col-md-6
* Note: (full width is 12) (md refers to - laptop screen, sm - tablet, xs - mobile device)
* Note: For Bootstrap4 - small mobile device is default (xs has no meaning)
* result is as follows - Note: m-auto means centre the contents (as in margin auto) 
```
      <div class="container">
          <div class="row">
              <div class="col-md-6 m-auto">
                    <h1>Mongo file uploads</h1>
              </div>
          </div>
      </div>
```
* further styling to centre the text and set margin to 4px above and below (my-4)
```
                    <h1 class="text-center display-4 my-4">Mongo file uploads</h1>
```
* display-4 is an enhanced styling with sizes like h1,h2,h3,h4 - display-1, display-2, display-3, display-4,...
* .custom-file.mb-3 <tab>
* Means custom file with margin bottom of three
* input:file <tab>
* set the input type of file
* input:submit <tab>
* generates an input of type submit
* Note: The top level can be container-fluid that means use entire width of the device
* Note: container has one unit column spacing on both sides of the box.  
* The result looks like this
```
    <div class="container">
      <div class="row">
        <div class="col-md-6 m-auto">
          <h1 class="text-center display-4 my-4">Mongo file uploads</h1>
          <form action="/upload" method="POST" enctype="multipart/form-data">
            <div class="custom-file mb-3">
                <input type="file" name="file" id="file" class="custom-file-input">
                <label for="file" class="custom-file-label">
                    Choose file
                </label>
                <input type="submit" value="Submit" class="btn btn-primary btn-block">
            </div>
        </form>
        </div>
      </div>
    </div>
```

