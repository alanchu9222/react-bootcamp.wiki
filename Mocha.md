* Mocha
* Describe - to describe a group of tests
* IT - to describe one test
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

