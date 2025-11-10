# Required Properties


## name
```json
"name": "test"
```
This is the unique identifier of the tool used to generate the tool RegistryName. This value **MUST**
be unique from other prospecting picks.

This value does not have to be unique to other tool types as it will be modified internally. The
example will generate a RegistryName equal to `stripmining:prospecting_pick_test`.


## displayName
```json
"displayName": "Test Prospecting Pick"
```
This is the display name of the tool itself. This value does not have to be unique and supports any
UTF-8 encoded character. That means that the display name will support any letter supported by
vanilla Minecraft.


## craftingMaterial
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


## color
```json
"color": {
    "red": 255,
    "green": 255,
    "blue": 255
}
```
This is the base color of the tool. The tool sprite texture will be generated based on this color. The
values for `red`, `green`, and `blue` correspond to RBG color values and must be between 0 and 255.

For more precise control over the tool coloration, check out the
[Template Color Customization](https://github.com/Invadermonky/StripMining/wiki/Template-Color-Customization)
section of this wiki.

---

# Optional Properties

## tier *(default = 1)*
```json
"tier": 1
```
This controls the appearance of the tool. StripMining prospecting picks only have one tool design. This
design is based off of a template where the coloration of the tool is generated from the base tool
color set with the  `color` property.

![](https://github.com/Invadermonky/StripMining/blob/master/icons/images/Prospecting%20Pick.png?raw=true)

Accepted Values are 0 or 1.

> [!NOTE]
> Setting the `tier` value to 0 will disable dynamic sprite generation, allowing the use of custom models and textures.

## scanradius *(default = 6)*
This setting determines how many blocks will be scanned. The scan radius determines the volume of blocks scanned centered
on the prospected block. A scan radius of 6 will scan all blocks in a 13x13x13 cube for ore. This volume can be reduced to 13x7x7 by the `directional` setting (more information below).


## directional *(default = true)*
This setting causes the block scan to be directional based on the clicked face of the prospected block. If set to `true`
The pick will not scan blocks above or in front (the direction of the player) of the interacted block, meaning that any 
detected blocks can only be behind, left, right, or down from the clicked block. The pick will still scan vertically if
the player clicks on the bottom face of any block.

Setting this to `false` makes the pick much less accurate when triangulating ore locations, but it will be better at giving 
players a general sense of all ores in their vicinity.


## accuracy *(default = 1.0)*
This setting determines how accurate the tool is when detecting ores. Each time the tool scans a non-air block, 
there is a `(1.0 - accuracy)` percent chance to skip the block entirely prior to checking whether it is a configured
ore block.

| Accuracy |           Chance          |
| :------: | :-----------------------: |
|    1.0   |  0% chance to skip blocks |
|    0.6   | 40% chance to skip blocks |
|    0.2   | 80% chance to skip blocks |

## oreBlacklist
This setting allows you to determine the tool-specific ore blacklist. The default prospecting pick blacklist and whitelist is 
inherited from the global configuration found in the `stripmining.cfg` folder. Should you wish to exclude a specific
ore when prospecting with this tool, you can place the value here.

### Syntax
```json
"oreBlacklist": [
  "block=minecraft:stone",
  "block=minecraft:stone:1",
  "ore=oreGold",
  "type=ore"
]
```
- `block=minecraft:stone` - This will blacklist all variants of blocks that share the `minecraft:stone` block id. (e.g. Stone, Granite, Andesite, Dioriite)
- `block=minecraft:stone:1` - This will blacklist only the block with the id `minecraft:stone` with a meta value of 1 (e.g. Granite)
- `ore=oreGold` - This will blacklist all blocks with the ore dictionary name `oreGold`
- `type=ore` - This will blacklist all blocks with an ore dictionary name containing "ore" (e.g. `oreCoal`, `oreIron`, `oreGold`...)

### Whitelist/Blacklist Priority 
1. Tool Whitelist (json `oreWhitelist`) <- Highest Priority
2. Tool Blacklist (json `oreBlacklist`)
3. Global Blacklist (`stripmining.cfg`)
4. Global Whitelist (`stripmining.cfg`)

## oreWhitelist
This setting allows you to determine the tool-specific ore whitelist. The normal prospecting pick blacklist and whitelist is 
inherited from the global configuration found in the `stripmining.cfg` folder. Should you wish to include a specific
ore when prospecting with this tool, you can place the value here.

### Syntax
```json
"oreWhitelist": [
  "block=minecraft:stone",
  "block=minecraft:stone:1",
  "ore=oreGold",
  "type=ore"
]
```
- `block=minecraft:stone` - This will whitelist all variants of blocks that share the `minecraft:stone` block id. (e.g. Stone, Granite, Andesite, Dioriite)
- `block=minecraft:stone:1` - This will whitelist only the block with the id `minecraft:stone` with a meta value of 1 (e.g. Granite)
- `ore=oreGold` - This will whitelist all blocks with the ore dictionary name `oreGold`
- `type=ore` - This will whitelist all blocks with an ore dictionary name containing "ore" (e.g. `oreCoal`, `oreIron`, `oreGold`...)

### Whitelist/Blacklist Priority 
1. Tool Whitelist (json `oreWhitelist`) <- Highest Priority
2. Tool Blacklist (json `oreBlacklist`)
3. Global Blacklist (`stripmining.cfg`)
4. Global Whitelist (`stripmining.cfg`)

### Putting it all together (See [here](https://github.com/Invadermonky/StripMining/blob/master/icons/prospecting_per_tool_settings.gif))
The combination of global and tool-specific blacklists and whitelists allow you to create tools specific to your needs.
It is very easy to create tools used to search for specific ores or resources. (Examples produced assuming default global
blacklist/whitelist configuration) 

- Diamond Finder - only looks for diamond ore in nearby blocks
```json
"oreBlacklist": [
  "type=ore"
],
"oreWhitelist": [
  "ore=oreDiamond"
]
```
- Granite Finder - searches for deposits of granite in nearby rocks
```json
"oreBlacklist": [
  "type=ore"
],
"oreWhitelist": [
  "block=minecraft:stone:1"
]
```


## harvestLevel *(default = 2)*
```json
"harvestLevel": 2
```
This controls the harvest level of the tool.

| Harvest Level |   Material   |    Equivalent     |
|:-------------:|:------------:|:-----------------:|
|       0       | Stone / Coal |   Wood Pickaxe    |
|       1       |     Iron     |   Stone Pickaxe   |
|       2       |   Diamond    |   Iron Pickaxe    |
|       3       |   Obsidian   |  Diamond Pickaxe  |
|       4       |     N/A      | (Tinker's) Ardite |


## durability *(default = 250)*
```json
"durability": 250
```
This controls the maximum durability of the tool or how many blocks it can harvest before breaking.
The standard calculation for this value is `pickaxeDurability = prospectingPickDurability`.


## efficiency *(default = 3.0)*
```json
"efficiency": 3.0
```
This controls how fast the tool can break a block.

|      Tool       | Efficiency |
|:---------------:|:----------:|
|  Wood Pickaxe   |    2.0     |
|  Stone Pickaxe  |    4.0     |
|  Iron Pickaxe   |    6.0     |
|  Gold Pickaxe   |    12.0    |
| Diamond Pickaxe |    8.0     |


## damage *(default = 3.0)*
```json
"damage": 3.0
```
This controls how much damage the tool deals per swing. There is no standard calculation for this
value.

|    Weapon     | Damage |
|:-------------:|:------:|
| Wooden Sword  |  4.0   |
|  Stone Sword  |  5.0   |
|  Iron Sword   |  6.0   |
| Golden Sword  |  4.0   |
| Diamond Sword |  7.0   |


## attackspeed *(default = -2.7)*
```json
"attackspeed": -2.7
```
This controls the how fast the tool can attack. An attack speed of -3.0 will allow the tool to
attack once every second. Pickaxe attack speed is normally -2.8.

## enchantability *(default = 14)*
```json
"enchantability": 14
```
This controls the enchantability of the tool, or how readily the tool accepts enchants.

|  Material  | Enchantability |
|:----------:|:--------------:|
|   Wooden   |       15       |
|   Stone    |       5        |
|    Iron    |       14       |
|    Gold    |       22       |
|  Diamond   |       10       |


## enchantable *(default = true)*
```json
"enchantable": true
```
This controls whether the tool can be enchanted, or if enchants can be applied at an anvil.


## repairable *(default = true)*
```json
"repairable": true
```
This controls whether the tool can be repaired. Setting this to `false` will disable anvil repairing.


# Example Prospecting Pick Json
```json
{
  "name": "test",
  "displayName": "Test Prospecting Pick",
  "craftingMaterial": "ingotTest",
  "color": {
    "red": 255,
    "green": 255,
    "blue": 255
  },
  "scanradius": 6,
  "directional": true,
  "accuracy": 1.0,
  "oreBlacklist": [],
  "oreWhitelist": [],
  "harvestLevel": 2,
  "durability": 250,
  "efficiency": 3.0,
  "damage": 3.0,
  "attackspeed": -2.7,
  "enchantability": 14,
  "enchantable": true,
  "repairable": true
}
```