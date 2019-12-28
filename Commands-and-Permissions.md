# Commands

**/orefinder** or **/of** - Main plugin command. Displays help page when no arguments are given.

**/of give** - Gives player ore finder item (it's useless while it doesn't have any ores added)

**/of addore [player] [ores]** - Adds ability to find specified ore(s) to Ore Finder item held by specified player. They will appear in the item description. 

**/of findores [player] [radius] [time] [ores]** - Highlights specified ores without using an item. Useful on spectator mode. 

**/of disable [player]** - Disables ore finding for specified player.

## Arguments explanation

**[player]** - The player the action will be performed on.

**[radius]** - Amount of **CHUNKS** (one chunk is in size of 16x16 blocks) in which ores will be highlighted.

**[time]** - Amount of time in seconds after which ores finding will be automatically disabled. Use **none** instead of a number to enable it for unlimited time.

**[ores]** - List of ores that will be highlighted (or added to Ore Finder item). Ores list is available below. You can add multiple ores at once, just separate them with comma (example: DIAMOND,EMERALD)


## Available ores

- COAL
- IRON
- GOLD
- REDSTONE
- LAPIS
- DIAMOND
- EMERALD
- QUARTZ

# Permissions

**orefinder.command** - Allows player to use all plugin commands.

**orefinder.use** - Allows player to use Ore Finder item.

**orefinder.*** - Gives access to all plugin features.




