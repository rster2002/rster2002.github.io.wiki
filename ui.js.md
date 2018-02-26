# Installation
Install ui.js on your website by placing this: `<script src="https://rster2002.github.io/api/ui.js">` in the head of your website. This script need jQuery (`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>`)

# Usage
To use ui.js, you use the appendix `uijs`. For example, if you want to use notify, just type `uijs.notify.open()`. Some functions have sub-functions. You can find those below.

# Using this wiki
If there are options for a function, its in the format: (Type : Default value)

# Functions
## Notify
Notify lets you post a quick notification on the bottom of the users screen. This is handy for quick notes that shouldn't interupt the user.

### Usage
To use the notify function, you use `uijs.notify.open(options)`, where options is an object with the options for the notify function. You can find de options below. You can't have more than one notify open at once, so when a notify is triggered while a other is still open, the first one will be closed.

* `text` (String) Is the content of the notify.
* `btnText` (String) Is the text that is displayed on the button for a actions.
* `btnAction` (Function) Is javascript code that will be ran when the action button is pressed (no function by default).
* `btnClose` (Boolan) Is if the notify should close when the action button is pressed (true by default).
* `autoClose` (Number) Is the time in miliseconds after wich the notify automaticly closes. If not defined, notify will not auto close.

You can manualy close a notify by using: `uijs.notify.close()`.

## Box
A box is like an alert but in the DOM and more customizable.

### Usage
To create a box, just use `uijs.box.open(options)`, where options is an object where options under here can be set.
You can only have one box open at once

* `title` (String : "Title") Sets the title for the box.
* `content` (String : "Content") Sets the content for the box.
* `btnFalse` (String : "False") Sets the text for the 'false' button.
* `btnTrue` (String : "True") Sets the text for the 'true' button.
* `onFalse` (Function : uijs.box.close();) Sets a function for when the 'false' button is pressed.
* `onTrue` (Function : uijs.box.close();) Sets a function for when the 'true' button is pressed.
* `buttonsClose` (Boolan : true) If true it closes the box when either the 'false' or 'true' button is pressed.