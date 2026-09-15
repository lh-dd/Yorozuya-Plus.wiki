Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
Name module in configuration:<br>
**module.accuracy_effect**<br>
Description:<br>
Introduces a new formula for calculating accuracy.<br>
Enables effect accuracy from jewely, items, siegekit etc.<br>

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| hit | string | Type calculation for avoid from attacks. Default: standart |

Available values for attribute "hit"

| Value | Description |
| - | - |
| standart | default mechanism with base accuracy = 100 |
| one_to_one | mechanism in which you need to have the same (or higher) accuracy caution to hit target |
| gen | mechanism with calculation like gen attack |
