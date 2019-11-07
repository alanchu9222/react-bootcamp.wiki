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
2. Create Freestyle Project - Nightly Build
3. TAB: Build Triggers 
* Poll SCM
* Schedule = *5/****
4. TAB: Build Management
* Select GIT
* Repository URL: 
