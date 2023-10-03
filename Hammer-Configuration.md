### Required Properties
####name
```json
"name": "test"
```
This is the unique identifier of the tool. It is used to generate the tool RegistryName. This value
**MUST** be unique from other hammers.

This value does not have to be unique to other tool types as it will be modified internally. The
example below will generate a RegistryName equal to `stripmining:hammer_test`.
####displayName
```json
"displayName": "Test Hammer"
```
This is the display name of the tool itself. This value does not have to be unique and supports any
UTF-8 encoding character. That means that the display name will support any letter supported by
vanilla Minecraft.
####craftingMaterial
```json
"craftingMaterial": "ingotTest"
```
```json
"craftingMaterial": "minecraft:test_ingot"
```
```json
"craftingMaterial": "minecraft:test_ingot:3"
```
This is the crafting material used to generate the tool. This setting will determine the tool repair
 material a well as the crafting recipe if `generateRecipes` is enabled in`stripmining.cfg`.

Accepted values include OreDictionary strings, Items, and Items with metadata.
####breakarea
```json
"breakarea": {
    "height": 3,
    "width": 3
}
```