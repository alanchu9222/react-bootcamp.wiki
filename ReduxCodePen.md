### Setup
* Login Codepen
* Settings-Javascript-"Redux"
* console.clear()

### Model an Insurance company: Grider #134
* Action Creator - Action - Dispatch - Reducers - State

### Action Creator
* Person is dropping off a form
* CREATE_CLAIM, DELETE_CLAIM, CREATE_POLICY
```
// People droppping off a form
const createPolicy = (name, amount) =>{
  return {
    type: "CREATE_POLICY",
    payload: {
    name: name,
    amount: amount
  }
  };
};

const createClaim = (name, amount)=> {
  return {
    type: "CREATE_CLAIM",
    payload: {
    name: name,
    amount: amount
  }
  };
};

const deletePolicy=(name)=> {
  return {
    type: "DELETE_POLICY",
    payload: {
    name: name
  }
  };
};
```
### 