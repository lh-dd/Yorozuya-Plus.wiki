Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
Name module in configuration:<br>
**module.loot_exchange**<br>
Description:<br>
Autoexchange loot for currency<br>
Remark for settings:<br>
Setting the type of currency and the number of currency to be credited, for 1 unit, is regulated through scripts <br>
Type the currency in the field m_nMoney

| Type money | Value |
| - | - |
| Dalants | 16 |
| Gold | 17 |
| Point contribution | 18 |
| Pvp point | 19 |
| Processing point | 20 |
| Hunter point | 21 |
| Gold point | 22 |

Specify the number of currencies in the field

| Type money | Name field |
| - | - |
| Dalants or gold | m_nStdPrice |
| Point contribution and pvp point | m_nStdPoint |
| Processing point | m_nProcPoint |
| Hunter point | m_nKillPoint |
| Gold point | m_nGoldPoint |

Main settings

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| exchange_all | boolean | Enable mode when any raised loot will be exchanged for the currency specified in the script  |
