# unlock
* *ACE Inline Expansion**

Unlock the module's mutex.

Provides support for an automatic global-level mutex.

This mutex is recursive, so may be locked multiple times in the same thread
without blocking. You must call [$unlock()](lang/inline/unlock.md) an equal number of times to give
other threads access.

The mutex is initialized after "load-first" blocks, and may not be accessed
in load-first blocks. It is destroyed before "unload-last" blocks, and may not
be accessed in unload-last blocks.

## Valid Syntax
* $unlock()
## Parameters
There are no parameters to this inline expansion.