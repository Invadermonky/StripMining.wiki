## Required Properties
### name
```json
"name": "test"
```
This is the unique identifier of the tool. It is used to generate the tool RegistryName. This value
**MUST** be unique from other hammers.

This value does not have to be unique to other tool types as it will be modified internally. The
example below will generate a RegistryName equal to `stripmining:hammer_test`.
### displayName
```json
"displayName": "Test Hammer"
```
This is the display name of the tool itself. This value does not have to be unique and supports any
UTF-8 encoding character. That means that the display name will support any letter supported by
vanilla Minecraft.
### craftingMaterial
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

Accepted values include OreDictionary strings, Items, and Items with metadata. Items with NBT data are
not supported.
### breakarea
```json
"breakarea": {
    "height": 3,
    "width": 3
}
```





## Completed Example Script:
```json
{
  "name": "test",
  "displayName": "Test Hammer",
  "craftingMaterial": "ingotTest",
  "breakarea": {
    "height": 3,
    "width": 3
  },
  "color": {
    "red": 255,
    "green": 255,
    "blue": 255
  },
  "tier": 2,
  "harvestLevel": 2,
  "durability": 500,
  "efficiency": 5.4,
  "damage": 8.0,
  "attackspeed": -3.3,
  "enchantability": 14,
  "enchantable": true,
  "repairable": true
}
```