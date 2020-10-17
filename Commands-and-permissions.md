This page provides a overview of the commands ban offers, as well as various other permissions.


## Commands
Arguments in `<>` are required, arguments in `[]` are optional.

**Command**: `/ban <player> [reason]`.  
**Permission**: `ban.commands.ban`.  
**Description**: Bans the given `<player>`, optionally with your specified
`[reason]`.  

**Command**: `/unban <player>`.  
**Permission**: `ban.commands.unban`.  
**Description**: Unban the given `<player>`.  

**Command**: `/kick <player> [reason]`.  
**Permission**: `ban.commands.kick`.  
**Description**: Kicks the given `<player>` from the server, optionally with
your specified `[reason]`.  

**Command**: `/mute <player> [reason]`.  
**Permission**: `ban.commands.mute`.  
**Description**: Mutes the given `<player>`, optionally with your specified
`[reason]`.  

**Command**: `/unmute <player>`.  
**Permission**: `ban.commands.unmute`.  
**Description**: Unmute the given `<player>`.  

**Command**: `/history <player>`.  
**Permission**: `ban.commands.history`.  
**Description**: Gets the punishment history for the given `<player>`.  

## Notification permissions

| Permission node       | Description
|:---------------------:|:-----------
| `ban.notify.ban`      | Players will be notified when a player is banned
| `ban.notify.kick`     | Players will be notified when a player is kicked
| `ban.notify.mute`     | Players will be notified when a player is muted
| `ban.notify.warn`     | Players will be notified when a player is warned
| `ban.notify.lockdown` | Players will be notified on a lockdown

## Bypass permissions

These permission nodes will not *hinder* any punishments. They will only make
the punishments have *no effect*.

| Permission node       | Description
|:---------------------:|:-----------
| `ban.bypass.ban`      | Players will not be affected by a ban
| `ban.bypass.kick`     | Players will not be affected by a kick
| `ban.bypass.mute`     | Players will not be affected by a mute
| `ban.bypass.lockdown` | Players will not be affected by a lockdown
