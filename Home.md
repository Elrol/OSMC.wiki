## Information
This wiki will explain, in as much detail as possible, how to use the OSMC mod on your server.

## Skills
The main focus of the mod is the addition of [Skills](https://github.com/Elrol/OSMC/wiki/Skills).<br>
[Skills](https://github.com/Elrol/OSMC/wiki/Skills) are data driven which allows for a greater range of customization.

The config folder is located in the `root/config/OSMC/` folder.<br>
The player data for this mod is located in the `root/OSMC/` folder. It contains all of the player's skill info.

## Commands
There is one main command `/osmc`<br>
The sub commands are:
* `reload`: Reloads and refreshes the configs and caches for this mod. Just run it after making changes in the OSMC config folder
* `skill [skill id]`: Shows your skill info for the specified id
* `skill [skill id] [player]`: Shows the player's skill info for the specified id
* `skills`: Shows all of your skills
* `skills [player]`: Shows all of the player's skills
* `set [skill id] level [level]`: Sets your skill to the specified level
* `set [skill id] level [level] [player]`: Sets a player's skill to the specified level
* `set [skill id] exp [exp]`: Sets your skill to the specified amount of exp
* `set [skill id] exp [exp] [player]`: Sets a player's skill to the specified amount of exp
* `leaderboard [skill id]`: Shows the leaderboard for the specified skill