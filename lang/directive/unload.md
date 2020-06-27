# unload
* *ACE Directive**

Defines a code block for extra code to use during MM_UNLOAD.
End the block with ($#endunload)[lang/directive/endunload.md]

## Valid Syntax
* $#unload
* $#unload _type_
## Parameters
### type
_(Optional)_

first or last. by default, last.

"first" code is executed after interfaces are unregistered, but before
any other actions. "first" code is not called after a ($failload())[lang/inline/failload.md] directive.

"last" code is executed after everything is cleaned up except dependency
pointers, per-player-data and per-arena-data. this code will be called after a
 ($failload())[lang/inline/failload.md] directive.


