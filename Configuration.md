## `stripmining.cfg`
StripMining provides very basic configuration, allowing most of the config settings to be set on a per-tool basis within the tool Json files. However, there are a few global config settings that exist.

### `enableCarpenterAxes`
Enables or disables all Carpenter Axe tools. Should you wish to disable/remove a specific axe, simply delete its associated Json file.

### `enableExcavators`
Enables or disables all Excavator tools. Should you wish to disable/remove a specific excavator, simply delete its associated Json file.

### `enableHammers`
Enables or disables all Hammer tools. Should you wish to disable/remove a specific hammer, simply delete its associated Json file.

### `generateRecipes`
Generates default recipes for all StripMining tools. Setting this to `false` will disable all tool recipes.

### `loadDefaults`
Deletes the contents of all tool configuration folders and reloads all default tools. Once the load is complete, this setting will revert to `false`.

### `robustLogging`
Enables robust logging used to debug Json tool files. Log output will be printed to the `latest.log` found within the `logs` folder.