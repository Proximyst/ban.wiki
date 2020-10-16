This page provides a overview of the commands ban offers, as well as various other permissions.


## Commands
Arguments in `<>` are required, arguments in `[]` are optional.  


Command: `/ban <player> [reason]`  
Permission: `ban.commands.ban`  
Description: Bans the given `<player>`, optionally with your specified `[reason]`  

Command: `/unban <player>`  
Permission: `ban.commands.unban`  
Description: Unban the given `<player>`  

Command: `/kick <player> [reason]`  
Permission: `ban.commands.kick`  
Description: Kicks the given `<player>` from the server, optionally with your specified `[reason]`  

Command: `/mute <player> [reason]`  
Permission: `ban.commands.mute`  
Description: Mutes the given `<player>`, optionally with your specified `[reason]`  

Command: `/unmute <player>`  
Permission: `ban.commands.unmute`  
Description: Unmute the given `<player>` 

Command: `/history <player>`  
Permission: `ban.commands.history`  
Description: Gets the punishment history for the given `<player>` 

## Notification permissions
Permission node | Description
----------------|------------
`ban.notify.ban` | Players with this permission node will get notified when a player is banned
`ban.notify.kick` | Players with this permission node will get notified when a player is kicked
`ban.notify.mute` | Players with this permission node will get notified when a player is muted
`ban.notify.warn` | Players with this permission node will get notified when a player is warned
`ban.notify.lockdown` | Players with the `ban.bypass.lockdown` permission will get notified on a lockdown

## Bypass permissions
Permission node | Description
----------------|------------
`ban.bypass.ban` | Players with this permission won't be affected by a ban
`ban.bypass.kick` | Players with this permission won't be affected by a kick
`ban.bypass.mute` | Players with this permission won't be affected by a mute
`ban.bypass.lockdown` | Players with this permission won't be affected by a lockdown
