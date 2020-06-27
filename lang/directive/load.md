# load
* *ACE Directive**

Defines a code block for extra code to use during MM_LOAD.
End the block with [$#endload](lang/directive/endload.md)

## Valid Syntax
* $#load
* $#load _type_
## Parameters
### type
_(Optional)_

first or last. by default, first.

"first" code is executed before callbacks, advisers, and commands are set up.
use [$failload()](lang/inline/failload.md) in a "load-first" block only.

"last" code is executed after callbacks, advisers, and commands are set up.
however, it is still executed before interface implementations are registered.
 [$failload()](lang/inline/failload.md) is not allowed in a "load-last" block.


