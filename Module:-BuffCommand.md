Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\BuffCommand.json**<br>
Name module in configuration:<br>
**module.buffcommand**<br>
Description:<br>
Chat command for buffs, player must be in town, type your set trigger_word in chat to receive the set buffs.<br>

Settings in global.json

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| trigger_word | string | Chat word to receive buffs |
| buff_config | string | path to BuffCommand.json |

Settings in BuffCommand.json

| Attribute | Description |
| - | - |
| byEffectCode | 0 = Skill, 1 = Force, 2 = ClassSkill, 3 = Bullet|
| dWEffectIndex | Force/Skill id (= excel row number -3) |
| wDurSec | Buff duration |
| byLv | Force/Skill buff level (Class Skill should be 1) |

BuffCommand.json is expandable; you can remove or add extra buffs to each race.
