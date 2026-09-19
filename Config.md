**CPU Usage:**

If you are playing solo or with a few friends, you don't need to disable thread control/throttling. This is intended for larger/production servers.<br>

\rf\zoneserver\RF_Bin\Initialize\WorldSystem.ini<br>

[MainThread]<br>
SleepTerm = 15<br>
SleepValue = 10<br>
SleepIgnore = 0	<< enabled<br>

This will drastically reduce server cpu usage to <3%, if you lag or disconnect, re-enable it.<br>

The same goes for:<br>

\rf\zoneserver\RF_Bin\YorozuyaGS\global.json<br>

If you are playing solo or with a few friends, you don't need to enable main thread optimizations or movement checks for cheats.<br>