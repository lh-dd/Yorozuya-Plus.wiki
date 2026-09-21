**CPU Usage:**

If you are playing solo or with a few friends, you don't need to disable thread control/throttling. This is intended for larger/production servers.

\rf\zoneserver\RF_Bin\Initialize\WorldSystem.ini<br>

[MainThread]<br>
SleepTerm = 15<br>
SleepValue = 10<br>
SleepIgnore = 0	<< enabled<br>

This will drastically reduce server cpu usage to <3%, if you lag or disconnect, re-enable it.<br>

The same goes for:<br>

\rf\zoneserver\RF_Bin\YorozuyaGS\global.json<br>

If you are playing solo or with a few friends, you don't need to enable main thread optimizations or movement checks for cheats.

**SQL 2022 config:**

Requires: ODBC Driver 18 for SQL Server (x64)<br>

\rf\zoneserver\RF_Bin\rfacc.ini<br>
DBSTR = Provider=MSOLEDBSQL;Data Source=localhost;Initial Catalog=BILLING;Trusted_Connection=yes;<br>

\rf\account-login\RF_Bin\rfacc.ini<br>
DBSTR = Provider=MSOLEDBSQL;Data Source=localhost;Initial Catalog=BILLING;Trusted_Connection=yes;<br>

odbc.reg: [Download](https://github.com/lh-dd/RFOnline_misc/blob/main/wiki/reg/odbc.reg)<br>

**Reduce disk writes (sql 2022).**

ALTER DATABASE [RF_World]<br>
SET RECOVERY SIMPLE;<br>

ALTER DATABASE [RF_World]<br>
SET DELAYED_DURABILITY = FORCED;<br>

**Disable werfault on zone exit:**

werfault_exclude.reg: [Download](https://github.com/lh-dd/RFOnline_misc/blob/main/wiki/reg/werfault_exclude.reg)<br>