This is the main troubleshooting document for XCloner. If you are having issues with the restore process, [dedicated troubleshooting resources are available](https://github.com/watchfulli/XCloner-Wordpress/wiki/Troubleshooting-the-restore-process). 

### Table of Contents
- [Using the logs](#using-the-backup-logs)
- [Dropbox issues](#dropbox-issues)
- [WebDAV issues](#webdav-issues)

# Using the backup logs
XCloner has a robust logging feature (disabled by default) that will help when troubleshooting backup problems. 
## Enable logging
Enable logging by activating the feature in the XCloner `General Options` area of the settings. 
![Enable Logging](https://user-images.githubusercontent.com/3446372/82555134-d3a69f00-9b2c-11ea-86d7-6d60a27faa6a.png)
## Review the logs
Once logging is enabled, attempt to generate a backup. When the process is complete (even if the backup fails), visit the XCloner `Dashboard` and click `XCloner Debugger` tab. Review each step of the backup process to look for details on the errors that may be interfering with backup completion.  

# Dropbox issues
## invalid_access_token when uploading
### Observed Behavior
When uploading, an `invalid_access_token` error is displayed. The full error message may look like this:

`Client error: POST https://content.dropboxapi.com/2/files/upload resulted in a 401 invalid_access_token/. response: {"error_summary": "invalid_access_token/.", "error": {".tag": "invalid_access_token"}}`
### Possible Causes
1. Wrong `Access Token` entered in the Dropbox settings in XCloner.
1. Manually deleting or renaming the `App` folder at Dropbox.
### Solutions
1. Re-enter the `Access Token` in the Dropbox settings in XCloner.
1. Create a new `App` in Dropbox and configure XCloner per the [Dropbox Storage documentation](https://github.com/watchfulli/XCloner-Wordpress/wiki/Dropbox-Storage).

# WebDAV issues
## connection error
### Observed Behavior
When adding a WebDAV remote storage destination, clicking the `Verify` button produces the following error message:

`connection error: malformed`
### Possible Causes
1. Incorrect data in the `WebDAV Base Url` field.

### Solutions
1. Re-enter the data in the `WebDAV Base Url` field. Be sure to include the `https://` protocol. 