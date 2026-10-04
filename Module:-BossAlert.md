Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\BossAlert.json**<br>
Name module in configuration:<br>
**module.boss_alert**<br>
Description:<br>
Alerts for Pit Boss spawns and kills.<br>

Settings in global.json

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| announce_spawn | boolean | annouce boss spawns |
| announce_death | boolean | annouce boss deaths |
| announce_killer | boolean | include player name |
| whitelist | boolean | enable whitelist mode |
| alert_config | string | path to BossAlert.json |

Settings in BossAlert.json

| Attribute | Description |
| - | - |
| bosses | list of bosses |
| maps | list of maps |

BossAlert.json is expandable; you can add or remove.

"whitelist" mode will only show alerts for bosses in BossAlert.json, if disabled you will see them all.

Bosses missing from BossAlert.json with whitelist disabled will look like this:

"UpdateJson_Boss939 has spawned in UpdateJson_Map11"