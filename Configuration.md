# `stripmining.cfg`
StripMining provides very basic configuration, allowing most of the config settings to be set on a per-tool basis within the tool Json files. However, there are a few global config settings that exist.

## general
### `enableCarpenterAxes`
Enables or disables all Carpenter Axe tools. Should you wish to disable/remove a specific axe, simply delete its associated Json file.

### `enableExcavators`
Enables or disables all Excavator tools. Should you wish to disable/remove a specific excavator, simply delete its associated Json file.

### `enableHammers`
Enables or disables all Hammer tools. Should you wish to disable/remove a specific hammer, simply delete its associated Json file.

### `enableProspectingPicks`
Enables or disables all Prospecting Pick tools. Should you wish to disable/remove a specific prospecting pick, simply delete its associated Json file.

### `generateRecipes`
Generates default recipes for all StripMining tools. Setting this to `false` will disable all tool recipes.

### `loadDefaults`
Deletes the contents of all tool configuration folders and reloads all default tools. Once the load is complete, this setting will revert to `false`.

### `robustLogging`
Enables robust logging used to debug Json tool files. Log output will be printed to the `latest.log` found within the `logs` folder.

## prospecting
### `enableGameStageSupport`
Enables prospecting pick Game Stage support. Prospected staged ores will be hidden or have their names obscured if the player does not
the required game stage. See [here](https://github.com/Invadermonky/StripMining/blob/master/icons/prospecting_gamestage_support.gif).

### `enableProspectingSound`
Enables a new sound when prospecting for ores. You can disable this here if you find the sound loud or grating.

### `oreBlacklist`
Any blacklisted ores that will not be detected when scanning with prospecting picks. This setting will be
inherited by all Prospecting Picks, but can be modified using the tool-specific blacklist and whitelist.

#### Syntax
- `block=minecraft:stone` - This will blacklist all variants of blocks that share the `minecraft:stone` block id. (e.g. Stone, Granite, Andesite, Dioriite)
- `block=minecraft:stone:1` - This will blacklist only the block with the id `minecraft:stone` with a meta value of 1 (e.g. Granite)
- `ore=oreGold` - This will blacklist all blocks with the ore dictionary name `oreGold`
- `type=ore` - This will blacklist all blocks with an ore dictionary name containing "ore" (e.g. `oreCoal`, `oreIron`, `oreGold`...)

### `oreWhitelist`
Any whitelisted ores that will be detected when scanning with prospecting picks. This setting will be
inherited by all Prospecting Picks, but can be modified using the tool-specific blacklist and whitelist.

#### Syntax
- `block=minecraft:stone` - This will whitelist all variants of blocks that share the `minecraft:stone` block id. (e.g. Stone, Granite, Andesite, Dioriite)
- `block=minecraft:stone:1` - This will whitelist only the block with the id `minecraft:stone` with a meta value of 1 (e.g. Granite)
- `ore=oreGold` - This will whitelist all blocks with the ore dictionary name `oreGold`
- `type=ore` - This will whitelist list all blocks with an ore dictionary name containing "ore" (e.g. `oreCoal`, `oreIron`, `oreGold`...)

### `veinTrace`
The maximum number of ore blocks (as a percentage of nearby stone) that can qualify as a trace amount.

### `veinSmall`
The maximum number of ore blocks (as a percentage of nearby stone) that can qualify as a small amount.

### `veinMedium`
The maximum number of ore blocks (as a percentage of nearby stone) that can qualify as a medium amount.

### `veinLarge`
The maximum number of ore blocks (as a percentage of nearby stone) that can qualify as a large amount.