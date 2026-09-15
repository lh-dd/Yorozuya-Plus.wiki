Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\enchant.json** - is created automatically the first time you start up<br>
Name module in configuration:<br>
**module.enchant_chance**<br>
Description:<br>
Regulation chance to enchant items<br>

Settings in global.json

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| path_to_enchant_config | string | path to file with chances |

Settings in enchant.json

| Attribute | Type value | Description |
| - | - | - |
| item_save | array | Set of records regulating the chance of successful enchant item |
| item_destroy | array | Set of records regulating the chance of destroy item |
| gem_destroy | array | Set of records regulating the chance of destroy enchant |

Records attributes

| Attribute | Type value | Description |
| - | - | - |
| item_grade | integer | Grade item |
| chances | array | Chances of attempting to enchant [1, 2, ... 7] |
