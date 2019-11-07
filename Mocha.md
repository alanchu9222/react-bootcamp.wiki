# Setup React for automated testing
### 1 Create a Test Folder
* [Test Driven Development @4:40](https://www.youtube.com/watch?v=1JLG2tl3r9M&t=280)
* Create file: index_test.js

### 2 Create test: 
* Each with three parts (1) Describe - group of tests (2) it - one test (3) Expect - a single assertion about a test
```
describe('Local travel guide', ()=>{})
it('Login test', ()=>{})
expect(component.find('.comment-box')).to.exist;
```

### 3
### 4
### 5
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

