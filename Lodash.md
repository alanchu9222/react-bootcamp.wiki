* Lodash Mapkeys : Grider 248 - Merging lists of records



* Lodash Pick
```
var object = { 'a': 1, 'b': '2', 'c': 3 };
 
_.pick(object, ['a', 'c']);
// => { 'a': 1, 'c': 3 }
```
* Usage scenario
* To pass a record into EDIT component of a form : in order to initialize values
* Required: initialValues = { object }
* The object contains fields for the form