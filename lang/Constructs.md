# ACE Constructs

## Implementation block
Created with a ($#implement)[lang/directive/implement.md] directive.

Defines an interface implementation. Inside the block, define the functions in
the order they appear in the interface type (see the appropriate header that
defines the interface type.) All of the functions will automatically be assigned
to the interface.

The interface implementation will be registered on load or attach, and
unregistered on unload or detach. If there are still references to this
interface on unload or detach, the module will fail to unload or detach.

## Adviser block
Created with an ($#adviser)[lang/directive/adviser.md] directive.

Defines an adviser, which similar to an interface, follows a specific set of
functions. Inside the block, define functions in the order they appear in the
adviser type (see the appropriate header that defines the adviser type.) For
functions that should remain unimplemented, use ($null())[lang/inline/null.md]
instead.

The adviser will be registered on load or attach, and unregistered on unload
or detach.

## Command block
Created with a ($#command)[lang/directive/command.md] directive.

Defines a command function. The command function should always be of the form
void name(const char *, const char *, Player *, const Target *). Only one
function is allowed in the block.

String literals appearing outside of the function will be appended to the help
string for the command. Multiline string literals are not supported.

The command will be registered on load or attach, and unregistered on unload
or detach.

## Callback block
Created with a ($#callback)[lang/directive/callback.md] directive.

Defines a callback function. See the appropriate header that defines the type
of the function for your callback type. The callback function will be registered
on load or attach, and unregistered on unload or detach.

## Structure block
Blocks that contain a list of fields to appear in a struct. These are created by
($#arenadata)[lang/directive/arenadata.md] and
($#playerdata)[lang/directive/playerdata.md].

The only requirement is that each field definition be contained on one line,
however opening a nested struct is also permitted. Structure blocks perate under
the same (rules)[lang/Rules.md] as normal C structs.

## Extra-code block
Blocks that contain code as if they were inside a function, to be spliced into
other code functions later.
There are several kinds of extra-code blocks, all adding code to certain points
in the (entry point function)[lang/EntryPointFunction.md]:
* load-first
* load-last
* unload-first
* unload-last
* attach-first
* attach-last
* detach-first
* detach-last

The load/attach "first" blocks are meant to contain code that ascertains whether
requirements for the module to run are met. If they are not,
($failload())[lang/inline/failload.md] and
($failattach())[lang/inline/failattach.md] should be used. Resources obtained
during these blocks should be freed during unload/detach "last" blocks.

The load/attach "last" blocks are meant to contain code that sets up module
functionality, after requirements have already been confirmed. The $fail*
inlines will not work. Things registered here should be unregistered during
unload/detach "first" blocks.

These blocks may be created with ($#load)[lang/directive/load.md],
($#attach)[lang/directive/unload|$#unload]], [[lang/directive/attach.md], and
($#detach)[lang/directive/detach.md].

The variable "arena" is predefined for attach-first, attach-last, detach-first,
and detach-last blocks. Other variables may be pre-defined on extra-code blocks
but are not supported for use in modules and may be changed without notice or
regret in future versions, so they should not be relied upon.

