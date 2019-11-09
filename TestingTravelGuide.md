# Seven Steps to Automated Integration (& Unit) Test
### 1. Create the directory __tests__
### 2. Setup enzyme library
```
npm install enzyme enzyme-adapter-react-16
```
* Inside src directory create file setupTests.js
```
import Enzyme from "enzyme";
import Adapter from "enzyme-adapter-react-16";
Enzyme.configure({ adapter: new Adapter() });
```
### 3. Create App.test.js inside the __tests__ directory
```
import React from "react";
import App from "../App";
import { shallow } from "enzyme";
import NavBar from "../components/NavBar";
import TravelPlan from "../components/TravelPlan";
import TravelCards from "../components/TravelCards";
import Flash from "../components/Flash";
import Update from "../components/U_update";
import Delete from "../components/U_delete";

beforeEach(() => {
  wrapped = shallow(<App />);
});

it("shows a navbar ", () => {
  expect(wrapped.find(NavBar).length).toEqual(1);
});

it("contains flash box", () => {
  expect(wrapped.find(Flash).length).toEqual(1);
});

it("contains delete component", () => {
  expect(wrapped.find(Delete).length).toEqual(1);
});

it("contains update component", () => {
  expect(wrapped.find(Update).length).toEqual(1);
});

it("contains travel cards component", () => {
  expect(wrapped.find(TravelCards).length).toEqual(1);
});
it("contains travel plan component", () => {
  expect(wrapped.find(TravelPlan).length).toEqual(1);
});

```
### 3. Run tests
```
npm run test
```
### 4. Dealing with Redux. Test generate this error message:
*  Invariant Violation: Could not find "store" in the context of "Connect(NavBar)". Either wrap the root component in a <Provider>, or pass a custom React context provider to <Provider> and the corresponding React context consumer to Connect(NavBar) in connect options.
* Create Root.js
```
import React from "react";
import { Provider } from "react-redux";
import { createStore, applyMiddleware } from "redux";
import thunk from "redux-thunk";
import reducers from "./reducers";

export default ({ children, initialState = {} }) => {
  const store = createStore(reducers, initialState, applyMiddleware(thunk));
  return <Provider store={store}>{children}</Provider>;
};

```
* Updated index.js
```
import React from "react";
import ReactDOM from "react-dom";
import Root from "./Root";
import "./index.css";

import App from "./App";
ReactDOM.render(
  <Root>
    <App />
  </Root>,
  document.querySelector("#root")
);

```
### 5. Add test for asynchronous event 
* npm install moxios redux-mock-store
* Note: The "done" callback informs Jest that the function is not done until -explicitly informed in the code sequence 
* Note: toEqual - very useful to compare objects 
*      expect(store.getActions()).toEqual(expectedActions);
* Note: specify the stub request using regexp
* Begin and end with /
* Use escape character \ to precede / within the regexp expression
* Use .* to indicate multiple wildcard characters that follow the base url string "https://us1.locationiq.com"
```
    moxios.stubRequest(/https:\/\/us1.locationiq.com.*/, {
```
* GetCoordinates.test.js
```
import configureMockStore from "redux-mock-store";
import thunk from "redux-thunk";
import moxios from "moxios";

import expect from "expect";
import * as actions from "../actions";
import * as actionType from "../actions/types";

const middlewares = [thunk];
const mockStore = configureMockStore(middlewares);
const mockResponse = [
  {
    place_id: "223096476",
    licence: "https://locationiq.com/attribution",
    osm_type: "relation",
    osm_id: "1674849",
    boundingbox: ["33.9118643", "35.4809692", "66.2769486", "68.2663784"],
    lat: "34.75",
    lon: "67.25",
    display_name: "Bamyan, Afghanistan",
    class: "boundary",
    type: "administrative",
    importance: 0.67750134527724,
    icon:
      "https://locationiq.org/static/images/mapicons/poi_boundary_administrative.p.20.png"
  },
  {
    place_id: "223715324",
    licence: "https://locationiq.com/attribution",
    osm_type: "relation",
    osm_id: "6615182",
    boundingbox: ["34.6009477", "35.0034808", "67.3362545", "68.0415034"],
    lat: "34.794631",
    lon: "67.684334",
    display_name: "Bamyan, Afghanistan",
    class: "boundary",
    type: "administrative",
    importance: 0.62703292639971,
    icon:
      "https://locationiq.org/static/images/mapicons/poi_boundary_administrative.p.20.png"
  }
];
describe("Add coordinates actions", () => {
  beforeEach(function() {
    moxios.install();
  });

  afterEach(function() {
    moxios.uninstall();
  });

  it("adds coordinates before loading external data", done => {
    const expectedActions = [
      {
        type: actionType.ADD_COORDINATES,
        payload: {
          coordinates: { latitude: "34.75", longitude: "67.25" },
          key: "Bamyan-Afghanistan"
        }
      },
      { type: actionType.RESET_PLACE_DATA }
    ];

    const store = mockStore({
      placesInLocalStore: [],
      updateLocalStorage: undefined,
      coordinates: {}
    });

    moxios.stubRequest(/https:\/\/us1.locationiq.com.*/, {
      status: 200,
      response: mockResponse
    });
    moxios.wait(() => {
      store
        .dispatch(actions.loadDataExternal("Bamyan", "Afghanistan"))
        .then(() => {
          // return of async actions
          expect(store.getActions()).toEqual(expectedActions);
          done();
        });
    });
  });
});

```
### 6. Add test for menu selection event handling
### 7. Trigger from Jenkins

### References
* [Forbes Lindsay](https://youtu.be/veb-xTGZulY)
* [Jeremy Fairbanks](https://youtu.be/Eakp29J38YA)
* [Coder Journey](https://www.youtube.com/watch?v=f6Uk0qS_Lho&yt=436s)
* [Static Analysis with ESLint](https://www.youtube.com/watch?v=A4-2LeGVgpw&list=PL0y7qCn3hjLYDugaAueot3gbRjH5kOOnS&t=53)
* [Javascript Testing with Jest](https://www.youtube.com/watch?v=A4-2LeGVgpw&list=PL0y7qCn3hjLYDugaAueot3gbRjH5kOOnS&t=53)
* [E2E Testing with Web Driver](https://www.youtube.com/watch?v=A4-2LeGVgpw&list=PL0y7qCn3hjLYDugaAueot3gbRjH5kOOnS&t=53)
* [Webdriver IO](https://www.youtube.com/watch?v=MO8xeC-w2Og&list=PL8HowI-L-3_9Ep7lxVrRDF-az5ku4sur_)
* [TestProject](https://www.youtube.com/watch?v=qcoZ8cBLgL0)
* [Katalon](https://www.youtube.com/watch?v=0COATg2BsCY&t=77)
* [Headless Chrome](https://www.sitepoint.com/headless-chrome-node-js/)
* [Katalon Jenkins Publishing Results](https://www.youtube.com/watch?v=C2MhxKn0rno&t=58)
* [Docker on Heroku](https://medium.com/travis-on-docker/how-to-run-dockerized-apps-on-heroku-and-its-pretty-great-76e07e610e22)
* [Jenkins on Heroku](https://dzone.com/articles/setting-up-jenkins-to-deploy-to-heroku)
* [Installing jenkins on the cloud](https://salesforce.stackexchange.com/questions/189255/installing-jenkins-on-heroku)
* [Jenkins Elastic Beanstalk](https://medium.com/@rafiek/deploying-a-simple-jenkins-installation-to-aws-elastic-beanstalk-6336a4baa451)
* [Connecting Jenkins to Github](https://www.blazemeter.com/blog/how-to-integrate-your-github-repository-to-your-jenkins-project/)
* [Jenkins Docker - Elastic Beanstalk](https://www.youtube.com/watch?v=lBu7Ov3Rt-M)
* [Run tests locally when github commit detected, deploy on heroku](https://dzone.com/articles/setting-up-jenkins-to-deploy-to-heroku)
* [Webdriver - pytest- circleCI](https://medium.com/faun/in-order-to-create-automated-testing-in-a-continuous-integration-environment-you-will-need-to-35d9952ccca4)
* [E2E - gitlab ci/cd with WDIO](https://docs.gitlab.com/ee/ci/examples/end_to_end_testing_webdriverio/)
* [UNIT and INTEGRATION TEST - to add to jenkins](https://www.youtube.com/watch?v=EgJZv9Iyj-E)
* [Test Driven Development](https://www.youtube.com/watch?v=1JLG2tl3r9M)
# Test overview
1. End to End: Web Driver
2. Javascript: Enzyme - Jest/Mocha
3. Static Analysis: ES-Lint


# Execute and maintain Jenkins on localhost
1. Run Jenkins 
```
java -jar jenkins.war --httpPort=5555
```
2. Setup a project



# Seven Steps to Automate End to End Testing (Gianni Bruno)
## 1. Webdriver-v5 - Mocha - Selenium standalone
* Install runner plugin in vscode
* Create work folder on desktop - webdriverV5
```
npm i --save-dev webdriverio @wdio/cli mocha selenium-standalone 
@wdio/selenium-standalone-service
```
* Wdio test-runner and selenium-standalone service
 
## 2. **Create wdio config file:** 
### Specify the base URL and location of test scripts = ./test/**/*.js
```
C:\Users\alan\Desktop\webDriverV5> ./node_modules/.bin/wdio config

=========================
WDIO Configuration Helper
=========================

? Where should your tests be launched? local
? Where is your automation backend located? On my local machine
? Which framework do you want to use? mocha
? Do you want to run WebdriverIO commands synchronous or asynchronous? sync
? Where are your test specs located? ./test/**/*.js
? Which reporter do you want to use? spec
? Do you want to add a service to your test setup? chromedriver
? What is the base url? http://www.webdriveruniversity.com
```
* Comment out one line to avoid a possible error
```
  // Override default path ('/wd/hub') for chromedriver service.
  //path: "/",
```
* NOTE: Target options for the test automation
* Sauce: this is a cloud service that allows tests to be run on mobile devices and all types of browsers
* selenium-standalone: A browser is launched from a local machine: assumes that the browser has been separately preinstalled
* Note running in SYNC mode means that async operations will block the flow until complete and no need to use ASYNC AWAIT syntax (or then().catch() syntax)
* According to [webdriverV5-docs](https://webdriver.io/docs/sync-vs-async.html) 
```
To enable sync mode in it's only required to install @wdio/sync package, to disable sync mode uninstall @wdio/sync.
```
* In webdriverIOv4: wdio.config.js 
```
sync:true
```
### NOTE: Test framework options: Mocha, Jasmine, Cucumber
* Mocha/Jasmine/Chai are Behavior driven test frameworks
```
describe ("My First Test Suite", function() {
  it("introduces a test suite", function() {
    expect(true).toBe(true);
  });
})
```
* Mocha/Chai does not have assertion library
```
expect(true).to.equal(true);
```
* Jasmine has an assertion library
```
expect(car.go).toHaveBeenCalled();
expect(car.go).toHaveBeenCalledTimes(3);
```
* Cucumber: test cases can be written in plain English (gherkin language)
```
Given I am on the login page
When I enter valid credentials
Then I should see my account
```
* Cucumber not suitable for describing all possible behaviours required in a proper integration/end to end test (too cumbersome)
### WebdriverIO Code Example (Without test framework)
```
  browser.url("http://www.webdriveruniversity.com")
  .click("#login-portal")
  .getTitle()
  .then(function(title) {
    console.log("Title is:" + title);
  })
```
* Note: All tests in the TEST FOLDER are run concurrently when webdriver is executed
### Setup WebDriver IO to run Selenium Standalone Automatically
* Test Runner Services
* This service helps you to run Selenium seamlessly when running tests with the WDIO testrunner. It uses the well known selenium-standalone NPM package that automatically sets up the standalone server and all required driver for you.
* By default, google chrome, firefox and phantomjs are available when installed on the host system.
```
services:['selenium-standalone'],
```
* Installing the package - to use @wdio npm scope
```
npm install @wdio/selenium-standalone-service --save-dev
```
* Inside package.json
```
{
  "devDependencies": {
    "@wdio/selenium-standalone-service": "^5.0.0"
  }
}
```
## 3. Setup Babel - to support ES6 Testscripts : https://webdriver.io/docs/babel.html
```
npm install --save-dev @babel/core @babel/cli @babel/preset-env @babel/register
```
* babel.config.js
```
module.exports = {
    presets: [
        ['@babel/preset-env', {
            targets: {
                node: 12
            }
        }]
    ]
}
```
## 4. **Edit wdio.conf.js**: insert before function hook for Babel

* [Babel Ref](https://webdriver.io/docs/babel.html)
* Before a function is called, the following code is inserted to include BABEL into the code execution
* Look for the string "Runs before a WebdriverIO command gets executed."
```
before: function() {
    require('@babel/register')
},
```
* Look for mochaOpts
* To compile the code with BABEL - before running the MOCHA test scripts
```
    mochaOpts: {
        ui: 'bdd',
        timeout: 60000,
        compilers: ['js:@babel/register']
    },
```
## 5. Install/execute selenium
* Install
```
./node_modules/.bin/selenium-standalone install
```
* Execute
```
./node_modules/.bin/selenium-standalone start
```
## 6. Create Mocha test script: homepage-test.js
* Place this file in the test folder
* ./test/homepage-test.js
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
## 7. Update npm scripts in package.json
```
  "scripts": {
    "selenium-server":"./node_modules/.bin/selenium-standalone start",
    "test": "./node_modules/.bin/wdio wdio.conf.js"
  },
```
* TO RUN ALL THE TESTS in TEST folder with WEBDRIVER-IO
* npm run selenium-server
* npm run test


# Seven Steps to Automate with Jenkins
### 1. Download and install war file from jenkins.io to desktop
```
java -jar jenkins.war --httpPort=5555
```
* Install standard plugins. Setup admin user and password
### 2. Install the following plugins: nodeJS, html Publisher, post build Task
### 3. Align Jenkins with nodeJS: Global tool configuration
```
Name: Node
Install automatically
Packages to install: bower@~1.8.0 grunt-cli@~1.2.0
Global npm refresh hours: 72
```
* Apply and save
* Configure System
* checkbox: envronment variables
* Name: PATH
* Value: $PATH:C:/Program Files/nodejs/node_modules/npm/bin
* Apply and save
* Note - Forward slash
* Note- Bower is a package manager
* Note- Grunt is a task runner
### This error was encountered and to remedy this follow the instructions below
* Error: java.io.IOException: Cannot run program “sh”
* In Manage Jenkins -> Configure System -> Shell, set the shell path as
```
C:\Windows\system32\cmd.exe
or
C:\Program Files\Git\bin
```
### 4. Trigger test using jenkins
* CREATE NEW JOB - FREESTYLE PROJECT - Name: Webdriver University
* Click on ADVANCED button: Use custom workspace (Checkbox)
```
Directory: C:/Users/alan/Desktop/webDriverV5/node_modules/.bin
Name: Webdriver IO Framework
```
* Specify path of the test scripts - use forward slash
### 5. Configure the JOB
* Select Configure (Gear Icon on left panel)
* Checkbox - This project is parameterized
* Add Parameter
* Select STRING parameter
* Name: baseUrl
* Value: http://www.webdriveruniversity.com
* Checkbox - GIT Repository - To setup the github project association
### 6. Configure the JOB - Build Section
* Execute Shell
```
npm install
npm test -- --baseUrl="$baseUrl"
```
### 7. 

# Seven steps to Test Automation Reporting - Junit/Json/Allure
1. wdio.config.js
```
  reporters: [
    "dot",
    [
      "junit",
      {
        outputDir: "./reports/junit-results/"
      }
    ],
    ["json", { outputDir: "./reports/json-results/" }]
  ],
```
2. Install packages
```
npm install @wdio/dot-reporter --save-dev
npm install @wdio/junit-reporter --save-dev
npm install wdio-json-reporter --save-dev
npm install --save-dev @wdio/allure-reporter
npm install -g allure-commandline --save-dev
```
3. Generate allure reports (note path should use forward slash)
* Go to project folder
```
allure generate C:/Users/alan/Desktop/webDriverV5/reports/allure-results
```
* Launch the allure report
```
allure open
```
4.
5.
6.
7.

# Using Netstat
1. Find all ports in use
```
netstat -a -n -o
```
* -a Displays all connections and listening ports.
* -b Displays the executable involved in creating each connection or listening port. In some cases well-known executables host multiple independent components, and in these cases the sequence of components involved in creating the connection or listening port is displayed. In this case the executable name is in [] at the bottom, on top is the component it called, and so forth until TCP/IP was reached. Note that this option can be time-consuming and will fail unless you have sufficient permissions.
* -n Displays addresses and port numbers in numerical form.
* -o Displays the owning process ID associated with each connection.
2. Killing a task
```
taskkill /f /im notepad.exe
taskkill /pid 9764
```
3. Find a string in a report
```
windows:
netstat -na | find "8080"
bash:
netstat -na | grep "8080"
powershell:
netstat -na | Select-String "8080"
```