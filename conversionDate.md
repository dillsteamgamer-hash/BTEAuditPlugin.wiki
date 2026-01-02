# Conversion Date
If the world was converted from Cubic Chunks to Vanilla (as a result of Caves and Cliffs height expansion), then this field is used to put the date at which the conversion occured.  
This field is only mandatory if you want to use the [/reloadDatabaseWithAudodelete](https://github.com/dillsteamgamer-hash/BTEAuditPlugin/wiki/reloadDatabaseWithAutodelete) command.  
  
### Format
Last-Conversion-Date: YYYY-MM-DD  
  
Notes:  
- This should be the last date which any converted regions files should show as "created", if this date is incorrect it may cause improper deletion of data.
- I recommend setting it to at least 1 month after the conversion date, just to be safe.
- If you are not using the autodelete command, keep this set as 2000-01-01.