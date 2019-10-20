**Launch From Console**
```
code
```
**Multiple cursors**
[ctrl][alt][down]

**Format the code**
[ctrl][kf][kd]

**Replicate a block of code and place below**
[alt][shift][down]

**Select Multiple Cursors** [ALT][Click]
* [CTRL][D] Select a Word with Multiple Cursors
# Emmet
* Enable Emmet for React JSX files
```
File->Preferences->Settings
Look for icon at the top right hand side (page with a turnaround arrow) - Open Settings (JSON)
Edit the JSON settings file
    "emmet.includeLanguages": {
        "javascript": "javascriptreact"
    }
Restart VSCode
Test: div.ui.container[tab]
 

```
* ![tab] produces boiler plate
* link[tab] to enter link to stylesheet
* .classname [tab] produces: div with classname
* .classname*3 [tab] produces: div with classname (three copies)
* nav.menu [tab] produces: nav with classname=menu
* i.fab.fa-twitter produces 
```
<i class="fab fa-twitter"></i>
```
* i.fas.fa-eye
```
<i class="fas fa-eye"></i>
```
# Extensions Installed
* Prettier - On VSCode remember to set to true: Format on save Setting
```
CTRL-[,] editor.format-on-save = true
```
* [Format on save](https://stackoverflow.com/questions/39494277/how-do-you-format-code-on-save-in-vs-code)
* ES7/React/Redux/GraphQL Snippets
* Live Server: open with live server to use
* Ayu One Dark Pro
* Bracket Pair Colorizer