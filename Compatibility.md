# Compatibility
This plugin is compatible with all versions of Minecraft, and all tested versions of paper 1.21.  
That being said, some features may require special versions to use, see below.
***

This sub-section shows the versions of Minecraft that the "[/reloadDatabaseWithAutodelete](https://github.com/dillsteamgamer-hash/BTEAuditPlugin/wiki/reloadDatabaseWithAutodelete)" command will work for. This only includes versions that I can confirm work (any snapshots/beta versions of plugins, even if within range, have not been tested, and may not work).  
Any servers that have ever generated terrain outside of these versions should not make use of the plugin without extensive testing with regions generated and converted in the same way the server would have.  
*Note: This section is for example only, it is still recommended to conduct tests on your test server.  
The plugin authors accept no responsibility for any data lost through usage of this plugin*  
**MCV = MineCraft Version**


***

Vanilla Minecraft
- MCV: 1.2.1 -> 1.21.10
  
Terra +-
- MCV: 1.2.1 -> 1.21.10
- Terra+-: Any Version

BuildTheEarthGermany Teleportation & ConosorCore (suggested by Zoriot)
- MCV: 1.2.1 -> 1.21.10
- Any version should work

Datapacks that expand world height
- MCV: 1.18+ 
- This will depend on datapack, but I cannot find any that alter the NBT file format, so should be fine


***
**__WARNING__  
Any servers that have used cubic chunks should not use the auto-delete command, this is due to uncertainty for how different methods convert the "cubes" to MCA chunks.**