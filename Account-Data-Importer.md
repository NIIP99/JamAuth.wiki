# Imports of Account Data
JamAuth is packed with a built-in Account Data Importer. It enables you to transfer player's account data from previous Auth Plugin to JamAuth Plugin. And here's a simple guide on how to use the Account Data Importer

### STEP 1: Identify previous Auth Plugin
We recognized that everyone uses different Auth Plugin for their MCPE Server. Therefore, we have implemented various types of  Data Importer in JamAuth to make things easier. At this moment, we've made JamAuth to support the transfer of Account Data from:
* SimpleAuth (YAML, MySQL, SQLite)
* ServerAuth (YAML, MySQL)

After you've identified the previous Auth Plugin you are using, you are now ready for the next step

### STEP 2: Starting to Import
To start the import process, you can call the Data Importer by using command:<br>
`/jam import <name> <type>`<br>
For example, if you're previously using SimpleAuth with YAML, then the command would be:<br>
`/jam import simpleauth yaml`

After the command is executed, JamAuth will start to check if the data is still exists and valid for transfer.
If no errors were given, JamAuth will ask you to confirm the Import Process by sending command:<br>
`/jam import confirm`

**PLEASE NOTE:** In order to import accounts from another Auth Plugin, some JamAuth Data will be cleared or modified. For example: existed JamAuth Account Data, Website forum data, some plugin settings, etc.

### STEP 3: Restart the server
After the import process is completed, a message will be sent to you to request you to restart the server. At that moment, just follow the instruction, restart your server and JamAuth will be ready to read the Account Data from another plugin and works as usual.
