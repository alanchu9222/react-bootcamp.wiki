# What to do when locked out of Jenkins
1. GO to SYSTEM environment variables - find out JENKINS_HOME
2. At jenkins home: look for config.xml
3. Set useSecurity to False
4. Delete the two xml tags below that.
5. Restart jenkins.
```
java -jar jenkins.war --httpPort=5555
```
6. Default setup: username=admin, password is found at 
```
C:\Users\alan\.jenkins\secrets\initialAdminPassword
```
7. To restore security: Manage Jenkins: Setup Security
* Checkbox select - enable security
* Select Jenkins own user database
* When Security is Enabled, Select Manage Users - to setup user passwords etc