Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
Name module in configuration:<br>
**module.chat_log**<br>
Description:<br>
Chat logging<br>
Note:<br>
Rotaion log - 24 hour<br>
Rotation by count files in folder - 30<br>

Example record from log(message in whisper chat):<br>
`[29.12.2017 12:41:01.124'549"1][Chat channel: far][Player ip:null][Player race:2][Player serial:10;Player name:7][Recipients:7][Message:test private message]`

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| folder | string | Path to folder with logs |
| circle | boolean | Enables logging circle chat |
| far | boolean | Enables logging whisper chat |
| party | boolean | Enables logging party chat  |
| race | boolean | Enables logging race chat |
| race_boss_cry | boolean | Enables logging race boss notify |
| guild | boolean  | Enables logging guild chat |
| map | boolean | Enables logging map chat |
| race_boss | boolean | Enables logging race boss chat |
| guild_est_sen | boolean | Enables logging guild est sen chat  |
| multi_far | boolean | Enables logging multi whisper chat |
| re_resentation | boolean  | Enables logging resentation chat |
| all | boolean | Enables logging all chat |
| trade | boolean | Enables logging trades chat |

