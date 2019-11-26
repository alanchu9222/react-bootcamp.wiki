### Regular expressions (regex) are special strings representing a pattern to be matched in a search operation.

# Example
```
const word = "HI THERE!!!"
word.replace(/[^\w]/g,"")
```
* Result == "HITHERE"
### Special terms
* Modifiers - g - global match, i - ignore case, m - multiline
* Brackets - [abc] --- (any character) , (red|green) --- (any word) 
* Metacharacters - \w (a-zA-Z0-9) \d (digit) \W (non word) \D (non digit) . (a single character)
* Quantifier (e.g. character n): n+ (one or more n), n{10} (ten n's), n{10,} (at least 10 n's) 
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

## An example
```
^[A-Za-z.\s_-]+$

^ asserts that the regular expression must match at the beginning of the subject
[] is a character class - any character that matches inside this expression is allowed
A-Z allows a range of uppercase characters
a-z allows a range of lowercase characters
. matches a period rather than a range of characters
\s matches whitespace (spaces and tabs)
_ matches an underscore
- matches a dash (hyphen); we have it as the last character in the character class so it doesn't get interpreted as being part of a character range. We could also escape it (\-) instead and put it anywhere in the character class, but that's less clear
+ asserts that the preceding expression (in our case, the character class) must match one or more times
$ Finally, this asserts that we're now at the end of the subject
```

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
* Meta characters (Shorthand)
```
\d - digit [0-9]
\w - alpha numeric and underscore (case insensitive)  [A-Za-z0-9_]
\s - space [ \t\r\n\f]
\t - tab
\D - [^\d]
\W - [^\w]
\S - [^\s]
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
const sanitized = s.toLowerCase().replace(/[^\w]|[_]/g, "");
```
* Additional characters
```
@ - : represent at and hyphen respectively, no special function
```
