# Welcome To ArcBot
Thanks for adding ArcBot to your discord server! When you added the bot, your server was registered with all of the default settings. **We do not recommend any server use the default settings!** Please continue reading the rest of this article to get information about how exactly you can change the ArcBot server settings to fit exactly what you need. If you have come to this page without having added the bot to your discord server, you can add it with this link: [Add ArcBot](https://discordapp.com/oauth2/authorize?client_id=422934237117677578&permissions=8&scope=bot).

# Settings
This section outlines the various commands and functionalities offered by ArcBot and describes the methods by which you, as a discord server owner, can change these settings to fit your needs. Please read the sections carefully before making any changes as changes may have unintended consequences.

At any time, if you wish to see the current settings for your server, you may enter `-arcbot`.

## Permissions
Each command and function is linked to a permission level. The first thing that you should do is link your existing server roles with the desired permission levels. Each permission level has access to a different set of commands -- this list is available in the `commands` section of this document. Each permission level has access to its own set of commands as well as all of the commands of the permission levels below it. As such, it is only necessary to set the highest desired permission level.

Permission Level Name | Description
--------------------- | ------------
Server Owner | This permission level is only available to the single user that owns the discord server. This permission level **cannot** be changed/edited, except by full transfer of discord server ownership.
Owner | This permission level has access to everything in the bot, except management of settings (which is reserved for the guild owner only.)
StaffTeam | This permission level has access to view other player data, execute staff commands and issue the majority of commands to the bot.
Donator | As of now, nothing has been planned for use of this role. You may assign it if you wish, but it does nothing.
Default | Every role has this permission level on default, you do not have to set any roles to have this permission.

To set permission levels, execute the following command in your server: `-arcbot permission [permission level] [@role]`
 * Make sure the `[permission level]` is a permission name from the table above.
 * Make sure the `[@role]` is the discord mention to an existing role on your server.

## TextChannels

The second most important thing that needs to be done is you have to initialize text channels. The bot issues statements into various text channels to keep the appropriate users informed of various situations. The following chart gives the text channel names (the name in the bot's register -- not necissarily the name of the actual discord text channel) registered by the bot and how they are used. It is important to note that, although not recommended, multiple channels may be set to the same text channel on discord.

Text Channel Name | Use
----------------- | ------
spam | The spam channel is used to send level changes and other various messages that are generally unimportant.
log | The channel used to log all commands and actions taken by the bot. This channel will be sent a large amount of messages which are related to the command use of users. Take care as to who may view this channel.
report | The channel used to publish user/staff reports from the `report` function. This channel should be reserved to staff only.
appeal | The channel used to publish ban appeals from the `appeal` function. This channel should be reserved to staff only.
apply | The channel used to publish staff applications from the `apply` function. This channel should be reserved to users that are involved in the staff acceptance process.

To initialize TextChannels, send the following command in the channel that you wish to initialize to the given name. `-arcbot textchannel [name]`
 * The `name` should be one of the names from the table above.

## Functions

What makes ArcBot different from all the other bots on discord is the function system. If you can understand how this system works, you understand ArcBot (and why we made it). Each function allows users to send perfectly formatted messages straight to the staff team through a private message system. By default, all functions are enabled; however, you are free to enable/disable functions as you see fit. The table below outlines each function's name, use and dependent commands. Bear in mind, turning off a function will also disable the commands that accompany it. You cannot disable the `discord` function, as this would disable commands entirely.

Function Name | Use | Related Commands
------------- | --- | --------
appeal | This function is a ban appeal system. Users of this function may submit ban appeals through private messages. These appeals are recorded and stored for use by the staff team. | `appeal`
apply | This function is a staff application system. Users of this function may submit staff applications through private messages. These applications are recorded and stored for use by the staff team. | `apply`
level | This function is the classic chat level system. Each user receives 1-20 points per message every 30 seconds. A leaderboard and individual level checking is available. | `level`, `leveledit`
report | This function is a user reporting system. Users of this function may submit reports through private messages. These reports are recorded and stored for use by the staff team. | `report`

To enable/disable a function, and all of its accompanying commands, execute the following command: `-arcbot function [function name] [enable/disable]`
 * Where `[function name]` is a name from the above table.
 * Where `[enable/disable]` is one or the other.

## Commands

As with all discord bots, commands are a primary method to interface with the bot. Each command has various sub-commands and each sub-command has its own usages, syntax and permissions. The table below lists command syntaxes, descriptions and permission levels for each sub-command. Feel free to reference this table when deciding which roles receive which permission levels. Remember, if a function is disabled, the accompanying commands are disabled with it. Furthermore, you are not permitted to disable the `-arcbot` command, as this would remove your ability to change settings on the bot.

To change the status of a command, execute the following command: `-arcbot command [command name] [enable/disable]`
 * Where `[command name]` is an invoke key from the following table.
 * Where `[enable/disable]` is one or the other.

Command Invoke Key | Command Syntax | Permission Level | Description
------------ | ------------------ | ---------------- | ----------------
arcbot | `-arcbot` | Server Owner | See the current settings for your server.
arcbot | `-arcbot command [command name] [enable/disable]` | Server Owner | Enable or disable the command with the given invoke key.
arcbot | `-arcbot function [function name] [enable/disable]` | Server Owner | Enable or disable a function with the given name.
arcbot | `-arcbot permission [permission level] [@role]` | Server Owner | Assign permissions to a particular role.
arcbot | `-arcbot textchannel [name]` | Server Owner | Designate the current text channel as the channel for a particular use.
level | `-level` | Default | See your own level stats.
level | `-level [@user]` | Default | See another player's level stats.
level | `-level leaderboard` | Default | See the stats of the top ten level users.
minecraft | `-minecraft` | Default | Get the status of Mojang services.
minecraft | `-minecraft head [in-game name]` | Default | See a render of a Minecraft user's head.
minecraft | `-minecraft skin [in-game name]` | Default | See a render of a Minecraft user's skin.
minecraft | `-minecraft uuid [in-game name]` | Default | Get the UUID of a Minecraft user.