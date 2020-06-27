# attach
* *ACE Directive**

Defines a code block for extra code to use during MM_ATTACH.
End the block with [$#endattach](endattach.md)

## Valid Syntax
* $#attach
* $#attach _type_
## Parameters
### type
_(Optional)_

first or last. by default, first.

"first" code is executed before callbacks, advisers, commands, and dynamic
per-player-data is set up for the arena. use [$failattach()](failattach.md) in an "attach-first"
block only.

"last" code is executed after callbacks, advisers, commands, and dynamic
per-player-data is set up for the arena. however, it is still executed before
interface implementations are registered for the arena. [$failattach()](failattach.md) is not
allowed in an "attach-last" block.


