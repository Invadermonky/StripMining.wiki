# Template Colors
StripMining features a template system used to generate tool sprites using a base color and a tool tier. The template works by taking the base color and darkening or lightening the color by a percentage, then substituting the new colors into the template using a color map. The following is a table listing the color adjustments and mapping.

|   Property   |  Color  |   RGB Value   |  Type   | Adjust % | Description                        |
|:------------:|:-------:|:-------------:|:-------:|:--------:|:-----------------------------------|
|  borderDark  |   RED   |   255, 0, 0   | Darken  |   -20%   | Used for dark borders              | 
| borderLight  |  GREEN  |   0, 255, 0   | Darken  |   -40%   | Used for light borders             |
| shadingDark  |  BLUE   |   0, 0, 255   | Darken  |   -60%   | Used for dark shading textures     |
| shadingLIght | YELLOW  |  255, 255, 0  | Darken  |   -80%   | Used for light shading textures    |
| reflectDark  | MAGENTA |  255, 0, 255  | Lighten |  ~+40%   | Used for dark reflection textures  |
| reflectLight |  CYAN   |  0, 255, 255  | Lighten |  ~+60%   | Used for light reflection textures |
|     N/A      |  WHITE  | 255, 255, 255 | Default |   N/A    | Equivalent to base color           |

While the template generation is effective enough in most cases, occasionally a color can appear too bright or too dark. In these cases, StripMining allows precise control over all template colors.
```json
  "templateColors": {
    "borderDark" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "borderLight" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "shadingDark" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "shadingLight" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "reflectDark" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "reflectLight" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
  }
```
## Template Color Properties
### borderDark _(Template Color - RED {255, 0, 0})_
### borderLight _(Template Color - GREEN {0, 255, 0})_
### shadingDark _(Template Color - BLUE {0, 0, 255})_
### shadingLight _(Template Color - YELLOW {255, 255, 0})_
### reflectDark _(Template Color - MAGENTA {255, 0, 255})_
### reflectLight _(Template Color - CYAN {0, 255, 255})_
# Completed Example Script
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
  "repairable": true,
  "templateColors": {
    "borderDark" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "borderLight" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "shadingDark" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "shadingLight" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "reflectDark" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
    "reflectLight" : {
      "red": 255,
      "green": 255,
      "blue": 255
    }
  }
}
```
