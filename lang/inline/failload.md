# failload
* *ACE Inline Expansion**

Used inside of a "load-first" extra-code block. If this point in the code is
reached, the module will fail to load and begin unloading, generally releasing
any resources it has obtained up to that point.

Resources obtained during the "load-first" block should be freed in an
"unload-last" block.

## Valid Syntax
* $failload()
* $failload(_messageFormat_)
* $failload(_messageFormat//, //..._)
## Parameters
### messageFormat
_(Optional)_

a printf format string that will be used for the
message recorded to the log for the reason why the module failed to load.

### ...
_(Optional)_

items required to fill in the pieces of the messageFormat string
(as many as are needed, separated by commas, just like using printf)

