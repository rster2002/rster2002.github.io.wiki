# Compatible Versioning
This is the second iteration of my versioning system. I'm creating this second version because the first version had some drawbacks:

* Did not support alpha versions aka versions that were internal and not distributed.
* Versioning for servers and API's
* Didn't had clear rules for when to increment what part of the versioning

I'm now going to address some of these issues and hopefully create a more compatible versioning system for my projects.

## Overview
There are now two types of releases using this system: open and closed. Open releases are releases everyone gets to see while closed releases are for people working internally on the project. This is indicated by the first part of the version code: the alphabetic character. If the character is a capital case letter, it's an open release and when it's a lowercase letter it's a closed release. For example: `va3.1` is a closed release while `vA3.1` is a open release. The last digit is shows how many closed versions there are, so `va9.31` shows that there are 31 internal versions for open version 9. The first digit shows the open version. But there something important to consider: when working on the first ever closed version the version code would be `va1.4` because you are _working_ on open version 1 (closed version 4). If you want to release it to the public (an open version) it would just change to `vA1.4`. Nothing else changes. When you then start working on the next version, the next version code would be `va2.1`, you only increment when you are _working_ on a release, not when releasing.

### 'Capital' versions
Capital versions is when there is a drastic change in the architecture of your application. This usually only indicated that the new version uses a whole new API (check [APIs](#apis)). There should intentionally be very rare occasions. In your version code it should look something like: `vC14.8` or `vH9.4`. If you ever run out of letters (aka you need a capital version after `vZX.X`) you should add a new character like so: `vAA8.6` (note that a closed version would look something like `vaa8.6`)

## Changelog
It's crucial to keep track of what changed and what was added and so on. A changelog contains a list of things that happened in that version which are all grouped using different symbols to differentiate different changes:

| Symbol | Meaning |
| :-: | :- |
| + | Addition like a new feature or new block of code. You also use this symbol to indicate starting on a feature |
| - | Deletion: any time something was removed |
| ~ | This indicates a change, anything that works differently in this version |
| * | Bug fix. Maybe the most important one of the all. Instead of stating it as a change, it has it's own symbol |
| ? | Indicates changes that have no visual impact. Things like performance upgrades, or some refractoring of some code | 

When creating the changelog, the items in the list should preferably be in the same order as in the table above: addiotions, deletions, changes, bugfixes, internal changes.

## APIs
This is an optional rule-set when you have an application that talks to an API. Because changes in the API are backwards compatible (most of the time) it's often not necessary to track the used API version. But if you do want to track the API, you should add a comma followed by the server version. This version could be in any format you like, even this one. Keep in mind to only track the minimum version of the API for that version to work. A couple of examples are: `va8.2,1.0.3` `vI6.17,vA3.7` etc.