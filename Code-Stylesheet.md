# Code stylesheet
Using a stylesheet in programming can help keep you code consistend.

* [Tabs, spaces line breaks etc](#Tabs-spaces-line-breaks-etc)
* [Variables and functions/methods naming](#Variables-and-functionsmethods-naming)
* [Spacing of keywords](#Spacing-of-keywords)
* [String formatting](#string-formatting)
* [Working with variables](#working-with-variables)
* [Functions and Methods](#functions-and-methods)
* [Classes and Objects](#classes-and-objects)
* [Importing](#importing)

## Tabs, spaces line breaks etc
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

## Variables and functions/methods naming
Variable, property, method, and function names are camelcase, meaning that if the variable consists of multiple words, the words are joined together and the second word is capitalized. For example: `first name` becomes `firstName`.

Classes, enums, and structs use PascalCase for their names. So `first name` becomes `FirstName`.

```cs
class Ticket {
    private User backingUser;
    public User user { get { return backingUser; } set { backingUser = value; } };

    public Ticket(User user) {
        backingUser = user;
    }

    public void setNewUser(Useruser) {
        backingUser = user;
    }
}
```

Backing fields have 'backing' in front of it to indicate it's a backing field. This makes sure that property names don't collide with class names. For example: if you have a class that holds a user, using the class naming rules the user class would be 'User', because of this we can't name out property using pascal case.

## Spacing of keywords
Variable decleration, console logs, that are stay on one line are grouped together (no white-space between them) like this:

```javascript
var i = 10;
var j = 20;
var k = 30;

console.log(i);
console.log(j);
console.log(k);
```

Even though in the folling example the keywords are not the same, or the lines don't do the same thing. They are still grouped because it can be can be viewed as one operation.

```javascript
// Grouped because console.log is a one-time operation within the context of the calculation of 'i'
var i = 1 + 10;
console.log(i);
```

Keywords/command that consists of multiple lines, have a margin of one white line, like to:
```javascript
console.log(i);
console.log(j);
console.log(k);

function someFunction() {
    // Body
}
```

There are never 2 white lines after each other:
```javascript
console.log(i);
console.log(j);
console.log(k);


function someFunction() {
    // Body
}
```
**The example above is very, very wrong.**

Comment's need to be added as part of a group. Comments should not have a empty line both above and below it.
```javascript
// Comment for the group with the console.log's
console.log(i);
console.log(j);
console.log(k);

// Comment for this function
function someFunction() {
    // Body comment
    console.log("Hey Hi Hello");
}
```

If statements have a margin of 1 white line, exept when the lines above and below are body definers:
```javascript
console.log(i);
console.log(j);
console.log(k);

if (k > i) {
    if (k > j) {
        // Body
    }
}
```

One line definitions using curly braces, like arrays in C#, have 1 space padding on either side. One line definitions using square braces don't have any padding. Arrays that are defined, follow the following pattern: `<value>,<space>`

```cs
int[] numbers = { 1, 2, 3 };
```

```javascript
var numbers = [1, 2, 3];
```

## String formatting
Strings are formatted by default using template literals (if available)
Javascript:
```javascript
var newString = `Hello ${name}, you are ${age} years old.`;
```

C#:
```cs
string newString = $"Hello {name}, you are ${age} years old."
```

When you have to do some operations on the variables (like converting to sting) use the Composite formatting:

C#:
```cs
Console.WriteLine("Hello {0}, you are ${1} years old.", name, age.ToString());
```

## Working with variables
Operations like adding, subtracting etc have different way's of doing that operation.

### Declaration
When creating variables, when possible, it should be declared in the same scope it will be used in. If a variable may never be mutated, there should be a default value. If it's impossible for a variable to be called without an operation before it, it can be unassigned.

```cs
// In this case, we assign 'input' later, and will never be used before it's assigned a value.
// Sum may be used without ever being mutated, so it needs a default value.
int input;
int sum = 0;
```

Variables should be declared in it's 'minimum' block. Aka the highest block possible. Take the following example:

```cs
void checkInput(string input) {
    bool inputValid = input.Length > 5 && input.Length <= 10;

    if (inputValid) {
        int inputLength = input.Length;
        Console.WriteLine("Valid Input of {0}", inputLength);
    } else {
        Console.WriteLine("Invalid Input");
    }
}
```

In this example, we declare `inputLength` inside of the if-block, because we don't need it outside of it. This makes it clear where a variable is used.

### Mutating
#### Change by one
When incrementing or decrementing an variable by one, the `++` or `--` operator should be used on the right side of the variable.
```cs
int i = 10;
int j = 12;

i++;
j--;
```

#### Math operations
When mutating a variable using simple math operation's, it should be done by using some simular operation like:
```cs
int i = 10;
int j = 10;
int k = 10;
int l = 10;

i += 2;
j -= 2;
k *= 2;
l /= 2;
```

## Functions and Methods
### One-action function
One-action functions are function that are usually used to parse one argument to another function, usually with some default arguments or when there is only a condition. When you declare such one-action function, when possible, use the arrow syntax.

```js
function greet(prefix, person) {
     Console.log(`${prefix} ${person}`);
}

const sayHello = person => greet("Hello", person);
const sayHi = person => greet("Hi", person);

const isPerson = person => person.length > 0;
```

### Parameters and Arguments
When calling a function or method with more than three parameters, use named parameters to help with readability.
```cs
void hello(string oneParameter) {
    return $"Hello {oneParameter}";
}

void greet(string parameter1, string parameter2) {
    return $"Hello {parameter1} and {parameter2}";
}

void greet(string parameter1, string parameter2, string parameter3) {
    return $"Hello {parameter1}, {parameter2} and {parameter3}";
}

// `hello` only needs one argument, so no named arguments are required.
hello("world");

// `greet` required two arguments, so no named arguments are required.
greet("world", "moon");

// `greet` required three arguments, so arguments are required.
greet(parameter1: "world", parameter2: "moon", parameter3: "sun");
```

### Arrangement
When possible, methods and functions should be arranged so that when reading a file from top to bottom, functions that call other functions should be defined underneath that function:

```js
function greetName(name) {
    if (isValidString(name)) {
        greet(name);
    }
}

function isValidString(string) {
    return string.lenght > 0;
}

function greet(name) {
    console.log(`Hello, ${name}!`);
}
```

## Classes and Objects
### Class with required values
When a class needs certain values, these should be added in the constructor.

```cs
class Song {
    public string title;
    public string author;

    public Song(string title, string author) {
        this.title = title;
        this.author = author;
    }
}
```

When creating an object from this class, use named arguments:

```cs
Song song = new Song(
    title: "Thunder",
    author: "Imagine Dragons"
);
```

## Importing
### Importing order
You should try to keep to the following order when importing:

| Data type | Example |
| :- | :- |
| Libraries/frameworks | `import vueChannel from "vue-channel"` / `import express from "express";` |
| Components/Classes | `import { Card, NavBar } from "./components.js";` |
| Data (variables, consts, static data) | `import { baseEndpoint } from "./config.js";` / `import gameCards from "./gameCards.json";` |
| Functions | `import serverCall from "./serverCall.js"` |

### Importing multiple
When importing a lot of functions/variables from a file, put the imports on separate lines:

```js
import {
    Card,
    NavBar,
    NavButton,
    ...
} from "./components.js";
```
> ###### Sidenote
> Whenever your import exceeds 60 characters on that line, you should use this rule.