* CI_CD_Deploy to Docker Hub -> Heroku
* [Deploy Via Docker Hub](https://www.youtube.com/watch?v=gdbA3vR2eDs&yt=61)

* 40 minute tutorial
* [JENKINS TUTORIAL](https://jenkins.io/doc/tutorials/build-a-node-js-and-react-app-with-npm/)
* Resources
```
Test React Application: https://github.com/jenkins-docs/simple-node-js-react-npm-app
Jenkins Docker Image:   https://hub.docker.com/r/jenkinsci/blueocean/
```
* Objective to build the 3 stage pipeline: Build, Test, Deliver

### Step 1: Download Jenkins docker image and login to the local Jenkins Server
```
docker run ^
  --rm ^
  -u root ^
  -p 8080:8080 ^
  -v jenkins-data:/var/jenkins_home ^
  -v /var/run/docker.sock:/var/run/docker.sock ^
  -v "%HOMEDRIVE%%HOMEPATH%":/home ^
  jenkinsci/blueocean
```
1. Launch jenkins: See the Unlock Jenkins page
```
http://localhost:8080
```
2. Copy the password string from the command line to the Unlock Jenkins Page and continue
3. Install suggested plugins
4. Create Admins User: save and finish
5. Select: Start Using Jenkins

### Step 2: Fork and clone the sample github Repo
1. Go to: https://github.com/jenkins-docs/simple-node-js-react-npm-app
2. Press the fork button: to create an instance in my github account
3. Git clone to local work directory
```
\Users\alan\Documents\GitHub
```

### Step 3: Create pipeline project in github

1. Give project a name, and select "CREATE PIPELINE". Provide description: simple 3 stage pipeline for react application.
2. TAB Pipeline: Definition = Pipeline script from SCM
3. SCM = GIT
4. Repo URL: This is the path inside the docker Image that is mapped to my localdrive /Documents/GitHub/simple-node-js-react-npm-app
```
/home/Documents/GitHub/simple-node-js-react-npm-app
```
5. Apply and save
6. Note. A Jenkinsfile is created and stored into the repository provided

### Step 4. Update the Jenkinsfile
1. Use content below
```
pipeline {
    agent {
        docker {
            image 'node:6-alpine' 
            args '-p 3000:3000' 
        }
    }
    stages {
        stage('Build') { 
            steps {
                sh 'npm install' 
            }
        }
    }
}
```
* Note: A blank docker image is downloaded and a BUILD process is specified
* Note: Npm install is performed on the local work directory 

2. At the Jenkins UI: CLick on Open Blue Ocean (Left Hand Side)
3. Click on RUN
### Step 5 Add a test stage to the Pipeline
```
pipeline {
    agent {
        docker {
            image 'node:6-alpine' 
            args '-p 3000:3000' 
        }
    }
    environment {
        CI = 'true'
    }    
    stages {
        stage('Build') { 
            steps {
                sh 'npm install' 
            }
        }
        stage('Test') {
            steps {
                sh './jenkins/scripts/test.sh'
            }
        }        
    }
}
```
* CI - means non interactive. The code will not be blocked by the script asking for user interaction
* A test stage is added to the script

### Step 6 Add Deliver stage to the Pipeline
```
        stage('Deliver') { 
            steps {
                sh './jenkins/scripts/deliver.sh' 
                input message: 'Finished using the web site? (Click "Proceed" to continue)' 
                sh './jenkins/scripts/kill.sh' 
            }
        }
```
### Step 7 Scheduling the test
1. Load Jenkins

