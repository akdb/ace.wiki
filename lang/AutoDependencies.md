# ACE Automatic Dependencies
Due to the overwhelming commonality of their use, ACE will look for common
interface pointer names and automatically add them to the module's required
global dependencies. For example, chat->SendMessage appearing in the code will
automatically put a dependency for I_CHAT on that pointer into the module.

Pointer Name | Interface Id | Interface Type | Notes
------------ | ------------ | -------------- | -----
aman         | I_ARENAMAN   | Iarenaman      | Also requested whenever per-arena-data is used
|cfg         | I_CONFIG     | Iconfig        |
|chat        | I_CHAT       | Ichat          |
|cmd         | I_CMDMAN     | Icmdman        | Also requested if there are any commands
|game        | I_GAME       | Igame          |
|lm          | I_LOGMAN     | Ilogman        | Always requested in every module
|ml          | I_MAINLOOP   | Imainloop      |
|pd          | I_PLAYERDATA | Iplayerdata    | Also requested whenever per-player-data is used
|prng        | I_PRNG       | Iprng          |
|net         | I_NET        | Inet           |

