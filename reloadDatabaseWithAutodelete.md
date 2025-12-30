# /reloadDatabaseWithAutodelete
## Description
Similar to /reloadDatabase, but will also delete any regions that have never been entered by a player.  
If "Test-Mode" is set to "true" in config then it will not delete any regions, and instead write a message to the console for each region.  
This command should only ever be used under the conditions set out in the [Compatibility Page](https://github.com/dillsteamgamer-hash/BTEAuditPlugin/wiki/Compatibility).  

## Permission
**BTEAuditPlugin.reloadDatabaseWithAutodelete**  
This command's risk level is categorized as "Very High: Deletes data without any human interference!"

## Warnings
This command automatically deletes data from the main world, it is highly recommended to test this with "Test-Mode" set to "true" in config before using it!

This has been tested on version 1.21 chunk generation only, however is designed to work on any version 1.2.1+ on vanilla, any plugins used to change how data is stored may not be compatible with this command.
  
Again neither Dillsteamgamer (Author) or any other individual, are not responsible for any data lost through usage of the command, always take regular backups.