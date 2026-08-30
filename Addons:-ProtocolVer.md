Settings are on the path:<br>
**\<Folder with ZoneServerUD_x64.exe\>\YorozuyaGS\global.json**<br>
Name module in configuration:<br>
**addon.protocol_ver**<br>
Description:<br>
Modify the default client-server dwProtocolVer<br>
Note:<br>
For the module to work it is also necessary to patch the client.<br>
List offset and value [placed here](https://github.com/lh-dd/Yorozuya/blob/master/patch%20list%20for%20client.txt)<br>

| Attribute | Type value | Description |
| - | - | - |
| activated | boolean | Activate module |
| value | hex(8) | dwProtocolVer |
