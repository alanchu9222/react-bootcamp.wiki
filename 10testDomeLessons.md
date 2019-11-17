### Testdome [Q1](https://www.testdome.com/d/react-js-interview-questions/304)
* The TextInput component renders an input element in the DOM and accepts a ref that is forwarded to that input element. Finish the FocusableInput component:
* The component should accept a focused prop.
* When the focused prop is changed from false to true, and the input is not focused, it should receive the focus.
* If on mounting the focused prop is true, the input should receive the focus.
```
class Input extends React.PureComponent {
  render() {
    let {forwardedRef, ...otherProps} = this.props; 
    return <input {...otherProps} ref={forwardedRef} />;
  }
}

const TextInput = React.forwardRef((props, ref) => {
  return <Input {...props} forwardedRef={ref} />
});

class FocusableInput extends React.Component {
  
  constructor() {
    super();
    this.ref = React.createRef();
  }

  render() {
    return <TextInput ref={this.ref} />;
  }

  // When the focused prop is changed from false to true, 
  // and the input is not focused, it should receive focus.
  // If focused prop is true, the input should receive the focus.
  // Implement your solution below:

  componentDidUpdate(prevProps) {
    if (prevProps.focused !== this.props.focused) {
      if (this.props.focused) {
        this.ref.current.focus();
      }
    }
  }

  componentDidMount() {
    if (this.props.focused) {
      //      alert("hello");

      this.ref.current.focus();
      console.log("set focus " + this.props.focused);
      this.setState({ focused: true });
    }
  }
}
FocusableInput.defaultProps = {
  focused: false
};

const App = (props) => <FocusableInput focused={props.focused} />;

document.body.innerHTML = "<div id='root'></div>";
const rootElement = document.getElementById("root");
ReactDOM.render(<App />, rootElement);
```
* Lessons learnt
### 1 Refs are initialised at the constructor
* Original code: 
```
  ref = React.createRef();
```
* Final code
```
  constructor() {
    super();
    this.ref = React.createRef();
  }
```
### 2 - Not possible to get the state of the input element (there is no property to indicate it has focus)
* Use a component state to track the focus() 
```
  componentDidMount() {
    if (this.props.focused) {
      this.ref.current.focus();
      this.setState({ focused: true });
    }
  }
```
### 3 Use previous state to check the change of state and turn on focus when the focus prop changes
```
  componentDidUpdate(prevProps) {
    if (prevProps.focused !== this.props.focused) {
      if (this.props.focused) {
        this.ref.current.focus();
      }
    }
  }
```
### 4 Watch how forwardRef is used
* In this example, the ref is passed down to the input element
* And used to control it
### 5 Watch how the Pure Component is used

### 6 To add focus to the DOM input element. Call the focus() method.

