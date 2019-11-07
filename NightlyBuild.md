[How to Schedule Jenkins](https://www.baeldung.com/jenkins-job-schedule)
### Objective
1. How to run a project build
2. How to setup a project build
3. How to schedule a project build

### Launch Jenkins
1. Launch
```
c:\work\jenkins
java -jar jenkins.war --httpPort=5555
```
* Install additional plugins: Install the following plugins: nodeJS, html Publisher, post build Task
* Setup Environmemt variables(note forward slash used for paths): 
```
Name: PATH
Value: $PATH:C:/Program Files/nodejs/node_modules/npm/bin
```
2. Create Freestyle Project - Nightly Build
3. TAB: Build Triggers 
* Poll SCM
* Schedule = */5 * * * *
4. TAB: Build Management
* Select GIT
* Repository URL: https://github.com/alanchu9222/kiwiscout.git
* Add credentials
* Credentials Provider: Jenkins
* Specify username/password for GIT
5. TAB: Build
* Execute Shell
* npm install
