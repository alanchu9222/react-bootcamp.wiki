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
### Dispatch is the "Form Receiver"


### Reducer is the appropriate "Department"
* Three reducers to handle to forms
* Existing Data is modified by the Action
```
const claimsHistory = (oldListOfClaims = [], action) => {
  if (action.type === "CREATE_CLAIM") {
    return [...oldListOfClaims,action.paylad];
  }
  // dont care
  return oldListOfClaims;
} 

const accounting = (bagOfMoney = 100, action) => {
  if (action.type === "CREATE_CLAIM") {
    return bagOfMoney-payload.action.payload.amount;
  } else if (action.type === "CREATE_POLICY") {
    return bagOfMoney+payload.action.payload.amount;
  }
  return bagOfMOney;
} 

const policies = (listOfPolicies=[], action)=>{
  if(action.type ==="CREATE_POLICY") {
    return [...listOfPolicies, action.payload.name];
  } else if(action.type ==="DELETE_POLICY") {
    return listOfPolicies.filter(name=> name !== action.payload.name);
  } 
  return listOfPolicies;
}
```

### Assembly of ACTIONS and REDUCERS
*
```
// Create store
const{createStore, combineReducers} = Redux;
const ourDepartments = combineReducers({accounting:accounting,claimsHistory:claimsHistory, policies:policies});
const store = createStore(ourDepartments);
```

### Run an Action and Examine the Store after the Action
```
const action = createPolicy('Alex',20)
store.dispatch(action);
console.log(store.getState())
```
### DESIGN OF SONGS - Project
1. React Design: (1) Song List (2) SOng List Component
2. Redux: (1) combineReducers (2) createStore
3. Design Requirements 
* Reducers(what state information do I need???): (1) List of Songs (2) Selected Song
* Action Creators (what events can result in change of state???): (1) Select a Song
### For every App
* The design should have a design for the Redux Store and a design for the component heirarchy
* ReduxReact components - Wrap around the react APP (1) Provider (2) Connect
1. Provider - wrap around the react app - is the godfather
2. Connect - MapStateToProps and Action Creators - is the angel (messenger of the gods)

### Complete Explanation in 5 minutes in Grider #142
* Code structure
```
src/components
src/actions
src/reducers
src/index.js
```
