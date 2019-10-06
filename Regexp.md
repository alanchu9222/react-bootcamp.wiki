# Javascript Regular expressions
* let reg = /(a-z)/ig;
* let reg2 = new RegExp(/(a-z)/,'ig');
* Commonly used patterns
```
const patterns={
telephone: /^\d{11}$/,
username: /^[a-z\d]{5,12}$/i,
password: /^[\w@-]{8,20}$/,
slug: /^[a-z\d-]{8,20}$/,
email: /^([a-z\d\.-]+)@([a-z\d-]+)\.([a-z]{2,8}])(\.[a-z]{2,8})?$/
}
```
* Note for email:
```
1. Any letters, numbers, dots or hyphens.
2. @ separator
3. Any letters, numbers or hyphens
4. . separator
5. Any letters
6. . separator
7. Any letters
```
* Note the last pattern within parentheses is optional - marked by the symbol ?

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
* Additional characters
```
@ - : represent at and hyphen respectively, no special function
```
