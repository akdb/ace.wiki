## ACE Beta 1 Release Notes

A public test of ACE for feedback, bug squashing, and suggestions.

### Obsolete
This release is obsolete, but is kept available for historical purposes.
Please use the [current beta 2 release](release/beta2.md) now, which has many bug fixes and additional features.

### Major functionality
* Generate full asss modules (especially the entry point function) from a builder language that lets the user specify specific asss patterns.
* Wrap asss constructs including callbacks, interfaces, commands, and advisers by automatically registering and unregistering them in the correct order.
* Specify what interfaces your module needs to successfully load, and ACE will fully handle and log any failures to obtain the interfaces.
* Automatic handling of "dynamic" per-arena-data and per-player-data, allowing full structures to only be allocated when they apply.
* Automatically prototype functions.

### Requirements
* asss 1.5.0rc1 or later
* Python 2.4 or later
* *Note:** If you are using python older than 2.6, you will have to change the
"as" on line 2148 to a comma so that the line reads as "except
ProcessingException, e:" Otherwise 2.6 is required.
