[Git Ignore Documentation](https://git-scm.com/docs/gitignore)
* For example, a pattern doc/frotz/ matches doc/frotz directory, but not a/doc/frotz directory; however frotz/ matches frotz and a/frotz that is a directory (all paths are relative from the .gitignore file).
* Node projects should at least contain the following
```
.env
node_modules/
```