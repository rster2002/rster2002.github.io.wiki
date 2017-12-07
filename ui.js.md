# Installation
Install ui.js on your website by placing this: `<script src="https://rster2002.github.io/api/ui.js">` in the head of your website.

# Usage
To use ui.js, you use the appendix `uijs`. For example, if you want to use notify, just type `uijs.notify.open()`. Some functions have sub-functions. You can find those below.

# Functions
## Notify
Notify lets you post a quick notification on the bottom of the users screen. This is handy for read-time actions such as when a player joins a game.

### Usage
To use the notify function, you use `uijs.notify.open(options)`, where options is a obj with the options for the notify function. You can find de options below. You can't have more than one notify open at once, so when a notify is triggered while a other is still open, the first one will be closed.

* `text` (String) Is the content of the notify.
* `btnText` (String) Is the text that is displayed on the button for a actions.
* `btnAction` (Function) Is javascript code that will be ran when the action button is pressed (no function by default).
* `btnClose` (Boolan) Is if the notify should close when the action button is pressed (true by default).
* `autoClose` (Number) Is the time in miliseconds after wich the notify automaticly closes. If not defined, notify will not auto close.

example: `uijs.notify.open({
   text: "Player 1 has joined your party",
   btnText: "Kick",
   btnAction: function(){
      kickPlayer();
      alert("Player has been kicked");
   },
   btnClose: true,
   autoClose: 3000
})`

You can manualy close a notify by using: `uijs.notify.close()`.