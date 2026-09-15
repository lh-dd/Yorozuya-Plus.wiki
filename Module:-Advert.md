Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
Name module in configuration:<br>
**module.advert**<br>
Description:<br>
Sending periodic messages to players<br>

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| records | array | Set of records with message |

Records attributes

| Attribute | Type value | Description |
| - | - | - |
| delay | integer | Interval with which players will receive a message from this record. Time is specified in seconds |
| hide_for_premium | boolean | Hide message for premium accounts |
| message | string | Message to be sent |
