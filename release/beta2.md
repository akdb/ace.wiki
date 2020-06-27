## ACE Beta 2 Release Notes
A public test of ACE for feedback, bug squashing, and suggestions.
Many minor bugs have been fixed from the first release, and some new features were added as well.

This version is called a "beta" because there's enough missing features that I would not call it "1.0"
and not even a "release candidate," there's more work to do for it to reach that special milestone. The first
beta was very raw, with some blockers and other bumps. Those bugs have since been fixed.
I had always planned a second preview release, so I'd like to think this beta is more of a preview release
than a rough product. Indeed, it has been used to produce modules in use in SSCE Hockey/Football Zone and SSCE Hyperspace.
The ultimate goal of the release is to find any lingering issues and requests to add to the final product while developing.


### Summary
* Supports struct definitions and allows structs in function parameters. (No need to use "struct structname" in functions anymore.)
* Fixes an issue where rerunning make after an ACE error would bypass ACE and compile a blank .acec file.
* Improved ace.mk makefile to be better aware of include paths normal C modules could already use.
* Should no longer care what kind of line-endings are used.
* Removes some major inefficiencies in the function parser.
* Produces modules that better separates and identifies user code pieces versus auto code.
* Updated to newer asss development version features and philosophies
* Many usability issues were resolved.
* Documentation has been updated since the last release.
* Other minor enhancements and bug fixes.
* See the [previous release](release/beta1.md) for older functionality.

### Full Issue List
<<milestone beta2>>

### Requirements
* asss 1.5.0rc1 or later. Older versions of asss may support some, but not all directives ACE uses.
* Python 2.4 or later. Note that Python 2.7 may be required in the 1.0 release.
