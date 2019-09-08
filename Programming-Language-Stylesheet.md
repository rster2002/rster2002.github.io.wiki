# Programming Language Stylesheet
Using a stylesheet in programming can help keep you code consistend.

### Tabs, spaces line breaks etc
Tab indents are equal to 4 spaces. When using functions or if statements in a language that uses brackets to define it's body, the opening brace is on the same line. When using an if statement, the statement and if keyword are seperated by one space. Example:
```javascript
if (<statement>) {
    // Body
} else {
    // Else body
}
```

Functions with parameters which are defined within brackets have no spaces between the function name and parameters.
```javascript
function awesomeFunction(<parameters>) {
    // Body
}
```

### Variables and functions/methods naming
Variable and function names are camelCase, meaning that if the variable consists of multiple words, the words are joined together and the second word is captialized. For example: `first name` becomes `firstName`.

### Grouping similar keywords/commands
Variable decleration, console logs, that are stay on one line are grouped together (no white-space between them) like this:

```javascript
var i = 10;
var j = 20;
var k = 30;

console.log(i);
console.log(i);
```