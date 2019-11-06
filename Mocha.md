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
    assert.strictEqual(title, "WebDriverUniversity.com");
  });
});
```

