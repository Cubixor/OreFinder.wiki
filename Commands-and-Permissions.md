# Commands

`/orefinder` or `/of` or `/of help` - Main plugin command. Displays help page when no arguments are given.

`/of give` - Gives player ore finder item (it's useless while it doesn't have any ores added)

`/of addore [player] [blocks]` - Adds ability to find specified blocks(s) to Ore Finder item owned by specified player. They will appear in the item description. 

`/of removeore [player] [blocks]` - Removes ability to find specified blocks(s) from Ore Finder item owned by specified player. 

`/of findores [player] [radius] [time] [blocks]` - Highlights specified ores without using an item. Useful on spectator mode. 

`/of listores` - Display available ores list. 

`/of disable [player]` - Disables ore finding for specified player.

`/of reload` - Reloads the plugin.

## Arguments explanation

`[player]` - The player the action will be performed on.

`[radius]` - Amount of **CHUNKS** (one chunk is in size of 16x256x16 blocks) in which blocks will be highlighted.

`[time]` - Amount of time in seconds after which ores finding will be automatically disabled. Use `none` instead of a number to enable it for unlimited time.

`[blocks]` - List of blocks that will be highlighted (or added to Ore Finder item). You can display available blocks list using `/of listores`. You can add new ones to the pugin config. You can add multiple ores at once, just separate them with comma (example: `DIAMOND_ORE,EMERALD_ORE`)


# Permissions

`orefinder.*` - Gives access to all plugin features.

`orefinder.command.*` - Allows player to use all plugin commands.

`orefinder.command.<command name>` - Allows player to use specified plugin command. Replace `<command name>` with command name, for example: `orefinder.command.give`

`orefinder.use` - Allows player to use Ore Finder item.




