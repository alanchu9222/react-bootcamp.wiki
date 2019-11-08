# Setup React for automated testing
### 1 Create a Test Folder
* [Test Driven Development @4:40](https://www.youtube.com/watch?v=1JLG2tl3r9M&t=280)
* Create file: index_test.js

### 2 Setup Test Env to run like a browser in Command Line: 
* Install jsdom, jQuery

### 3 Build helper function to render to the fake DOM
* react-add-ons-test-utils
* react-dom

### 4 Build a helper function that simulates events and attach to jQuery Object
* React testutils has a simulate function
### 5 Setup Chai Jquery
* Install chai, chai-jquery

### 6
### 7

# Mocha
### Mocha: Is for running tests
* gives us 'describe', 'it', 'beforeEach'
1. Describe - to describe a group of tests
2. IT - to describe one test
### Chai: is for Writing Tests
* Gives us 'Expect'
* Is a library for writing Tests
* Is a library for writing Assertions
```
describe('Local travel guide', ()=>{})
it('Login test', ()=>{})
expect(component.find('.comment-box')).to.exist;
```

### Installing mocha
* npm install -save-dev mocha
* Mocha file
```
const assert = require("assert");
describe("Test webdriveruni home page", () => {
  it("Validate whether the webdriver uni title is correct", () => {
    browser.url("./");
    const title = browser.getTitle();
    console.log("---------------------------------- MAIN Title is:" + title);
    assert.strictEqual(title, "WebDriverUniversity.com");
  });
  it("Check that the login button opens the Login portal page", () => {
    browser.url("http://www.webdriveruniversity.com");
    const elem = $("#login-portal");
    elem.click(); // clicks successfully on the element
    var windowIds = browser.getWindowHandles();
    browser.switchToWindow(windowIds[1]);
    const title2 = browser.getTitle();
    console.log("---------------------------------- LOGIN Title is:" + title2);
    assert.strictEqual(title2, "WebDriver | Login Portal");
  });
});
```
# How to Write Tests
### Before Each, After Each
```
describe('WebSocket test', function() {
    beforeEach(function(done) {
        // ...
    });

    afterEach(function(done) {
       // ...
    });

    it('response should be null', function() {
        assert.equal(response.result, null, 'Successful Authentification');
    });
});
```
### Types of tests
* [TDD - full stack academy](https://www.youtube.com/watch?v=1JLG2tl3r9M&t=468)
1. Correct Rendering: 
* Example: set up the comments, render the comments
* Method: Use before each to populate a component with data
* Set up a set of tests with "it" to check that expected features exist
* Example: Result component contains list item of length two
* Example: Result component contains the specific content supplied as input 
2. Simulate an Event:
* Example: simulate a button click before each test
* Example: Check the screen cleared after a submit event
* Example: Check that the form correctly loaded default content when first loaded
3. Check the action creators
* Example: when the action creator is called, check that the TYPE and PAYLOAD is as expected
4. Test the reducer
* Example: for a given TYPE, PAYLOAD, check that the state has changed accordingly 

## How to Decide What to test
### Black box testing
1. The tests shall not have any knowledge of the internal workings of the component under test
2. The test only checks the inputs and outputs
3. This makes the test suite scale-able - we are working at a higher level of abstraction
4. This problem is solved with - Enzyme library

### Make a list of the components 
* Each component has a responsibility - this responsibility is what we are going to test
* Example of what to test...
1. Test all actions-creators/Reducer
2. When user logs in - show cards
3. When user logs out - clear cards
4. When user selects place - show places
5. When user selects main - show cards

## Enzyme - types of rendering
1. Static - return html only - does not respond to events
2. Shallow - not including childeren
3. Full DOM - entire dom - is modifyable - responds to events
