# Regular expressions
* Find the first match for <pattern>
```
/<pattern>/ 
```
* Find all matches for <pattern>
```
/<pattern>/g
```
* Find all matches for <pattern> ignore case
```
/<pattern>/gi
```
* Find five or more matches for <pattern>
```
/<pattern>{5,}/gi
```
* Use range to specify a valid character: e.g. to specify 11 digit number
```
/[0-9]{11}/
```
* Meta characters
```
\d - digit
\w - alpha numeric and underscore (case insensitive)
\s - space
\t - tab
```
* Special characters
```
+ - one or more
\ - escape
[] - character set
[^] - (NOT) for the character set
```
* Begin and end - of the input string - begin with ^ and end with $
```
/^[a-z]{5}$/
```
* Only care about the end with $
```
/[a-z]{5}$/
```
* Only care about the beginning with ^
```
/^[a-z]{5}/
```
* Or Operator 
```
/pweet|tweet/
/(p|t)weet/
/(pet/toy/crazy) rabbit/
```
