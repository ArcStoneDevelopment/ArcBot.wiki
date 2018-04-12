# Commands
A full list of available commands (invoke keys, syntax, permission level and descriptions) is available below.

Command Invoke Key | Command Syntax | Permission Level | Description
------------ | ------------------ | ---------------- | ----------------
arcbot | `-arcbot` | Server Owner | See the current settings for your server.
arcbot | `-arcbot command [command name] [enable/disable]` | Server Owner | Enable or disable the command with the given invoke key.
arcbot | `-arcbot function [function name] [enable/disable]` | Server Owner | Enable or disable a function with the given name.
arcbot | `-arcbot permission [permission level] [@role]` | Server Owner | Assign permissions to a particular role.
arcbot | `-arcbot textchannel [name]` | Server Owner | Designate the current text channel as the channel for a particular use.
clear | `-clear all` | StaffTeam | Clear all the accessible messages from the current channel.
clear | `-clear [number of messages]` | StaffTeam | Clear the desired number of messages from the current channel.
help | `-help` | Default | Get a list of proper command usages and descriptions sent in private message.
help | `-help [command invoke]` | Default | Get all the available information about a command and its various subcommands.
level | `-level` | Default | See your own level stats.
level | `-level [@user]` | Default | See another player's level stats.
level | `-level leaderboard` | Default | See the stats of the top ten level users.
leveledit | `-leveledit block [@user]` | Owner | Ban a specific user from the level function.
leveledit | `-leveledit reset [@user]` | Owner | Reset a user's points/level data to 0.
leveledit | `-leveledit unblock [@user]` | Owner | Resume a user's access to participate in the level function.
minecraft | `-minecraft` | Default | Get the status of Mojang services.
minecraft | `-minecraft head [in-game name]` | Default | See a render of a Minecraft user's head.
minecraft | `-minecraft skin [in-game name]` | Default | See a render of a Minecraft user's skin.
minecraft | `-minecraft uuid [in-game name]` | Default | Get the UUID of a Minecraft user.
8ball | `-8ball [question]` | Default | Ask the bot a question.