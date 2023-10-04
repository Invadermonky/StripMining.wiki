Q: How do I disable specific tools?\
A: When StripMining first loads it will populate the config folder with default tools located in `config/stripmining/<toolFolder>`. Simply find the tool you wish to remove and delete the associated Json file.

\
Q: I messed up and want to restore default tools.\
A: Setting `B:loadDefaults=true` will completely reset all tool config folders, deleting their contents and restoring the default tool files. After the load is complete, the config setting will default to `B:loadDefaults=false`.