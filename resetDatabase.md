# /resetDatabase
## Description
Drops the "regions" table in the database, resetting it for a new audit.  
Must be followed by a reload command, before the next audit can take place.

## Permisson
**BTEAuditPlugin.resetDatabase**  
This command's risk level is categorized as "Medium: Does not delete any world data, but will reset the progress of the current audit"