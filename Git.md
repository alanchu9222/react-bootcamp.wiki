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