### Obscure error - unable to execute a script from Jenkins
* The script files must be checked in with permission set to 755 (as executable)
* To add as executable
```
git add --chmod=+x "filename"
```
* To update as executable
```
git update-index --chmod=+x path/to/file
git update-index --chmod=-x path/to/file
```
* To check the current state of the file
```
git ls-files --stage
C:\Users\alan\Documents\GitHub\kiwiscout\jenkins\scripts>git ls-files -s *.sh
100755 21ddafd83f3fb9ce64b6fa0f485f143d6aed0802 0       deliver.sh
100755 94ae46bf0082faedebdc90828ead64604a465cf2 0       kill.sh
100755 360d00b94e1503068844b4350da92cc5d626356a 0       test.sh
```
* Last three digits"755" indicates that the files are executeable
* 644 means otherwise
# Git - Remote
* To check which URL the repo is referenced to
```
git remote -v
``` 

# Git - Ignore 
```
touch .gitignore
vi .gitignore

[insert text] node_modules/
```
* Remove existing added items in the cache and renew it with the rules specified in gitignore
```
git rm -r --cached .
git add .
git commit -m "remove gitignore files"
git push `
```

# Git

* Unstage all files: git checkout -- .

# Workflow when starting a new project
* touch .gitignore
```
node_modules
```
* git init
* Note: in windows use the bash shell and vi
* git add .
* git commit .

* [Split a folder to a new repository](https://help.github.com/en/articles/splitting-a-subfolder-out-into-a-new-repository)