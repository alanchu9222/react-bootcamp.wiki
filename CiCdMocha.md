CI and CD with Mocha

* [CiCd-Mocha](https://medium.com/@mosheezderman/how-to-set-up-ci-cd-pipeline-for-a-node-js-app-with-jenkins-c51581cc783c)
* [Docker Deployment](https://www.youtube.com/watch?v=gdbA3vR2eDs&yt=61&t=30)

### Step 1
* Create a job: 
* Name = docker-app
* Job Type = pipeline
* Pipeline script
```
node {
stage('Scm checkout') {
git 'https://github.com/alanchu9222/kiwiscout.git'
}
}
```