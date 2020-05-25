# Table of Contents
- [Using the logs](#using-the-logs)
- [Restore Issues](#restore-issues)
   * [Could not run restore script](#could-not-run-restore-script-sent-hash-is-empty)
   * [CURL communication error](#curl-communication-error-with-the-restore-host)
   * [No database available](#no-database-is-available)
   * [autoload.php does not exist](#autoload-php-does-not-exist)
- [Dropbox issues](#dropbox-issues)
- [WebDAV issues](#webdav-issues)

# Using the logs
## Backup logs
XCloner has a robust logging feature (disabled by default) that will help when troubleshooting backup problems. 
### Enable logging
Enable logging by activating the feature in the XCloner `General Options` area of the settings. 
![Enable Logging](https://user-images.githubusercontent.com/3446372/82555134-d3a69f00-9b2c-11ea-86d7-6d60a27faa6a.png)
### Review the logs
Once logging is enabled, attempt to generate a backup. When the process is complete (even if the backup fails), visit the XCloner `Dashboard` and click `XCloner Debugger` tab. Review each step of the backup process to look for details on the errors that may be interfering with backup completion.  
## Restore logs
XCloner logs the restore steps by default. To troubleshoot problems with a restoration, review the `restore.log` file. This file can be found in the folder specified in the `Backup Storage Location` (XCloner settings). 

# Restore Issues
## Could not run restore script, sent HASH is empty
### Observed behavior
When accessing the restore script directly, the following error is displayed: `{"status":"404","statusText":"Could not run restore script, sent HASH is empty!","error":true,"message":"Could not run restore script, sent HASH is empty!"}`. 
### Possible Causes
The restore script is not meant to be accessed directly. 
### Solutions
Access the restore script from XCloner as described in the [Restoring a backup remotely documentation](https://github.com/watchfulli/XCloner-Wordpress/wiki/Restoring-a-backup-remotely).

## CURL communication error with the restore host
### Observed behavior
When performing a [remote restore](https://github.com/watchfulli/XCloner-Wordpress/wiki/Restoring-a-backup-remotely) the following error is displayed when trying to upload a backup to the remote host: `CURL communication error with the restore host. We have received no valid response from the remote host`. 
![Curl Error](https://user-images.githubusercontent.com/3446372/82831008-d8e15200-9e7c-11ea-9d1e-0530eb68a495.png)
### Possible Cause(s)
The remote site is protected by Apache's basic authentication (htpasswd).
### Solution(s)
1. Disable basic authentication.
1. Add the basic authentication credentials to the `xcloner_restore.php` script URL when connecting to the remote site. E.g. `https://user:password@domain.com/xcloner_restore.php` 
1. Upload the backup to the remote site/host via FTP. Return to the local site and click the `Skip Next` button on the `Restore Files Backup Available On Target Location` dialog.

## No database is available
### Observed behavior
During a restore, no database is available on the `Restore Database` dialog. 
### Possible Causes
1. The backup archive selected at the start of the restore process does not contain any database information.
1. The database information was not extracted from the backup archive.  
### Solutions
1. Verify that the backup archive includes a database backup. One way to do this is to download the backup, extract it to your PC, and look for folder in the root of the archive named `xcloner-xxxxx`. Open this folder and verify the presence of a file named: `database-backup.sql`. If this file does not exist, you'll need to create and use a new backup. 
2. When restoring the files, choose the `Only Database Backup` option and click `Restore`. This step will place a `xcloner-xxxxx` folder in the root of the site you are restoring to. Open this folder and verify the presence of a file named: `database-backup.sql`.

## autoload.php does not exist
### Observed behavior
During a restore, you may  see this error: `File "vendor/autoload.php" does not exists, please extract the vendor.tgz archive on the server or enable PHP Phar module!`
### Possible cause(s)
The PHP Phar module is not installed/enabled.
### Possible solution(s)
1. Install and enable the PHP Phar module.
2. When uploading the restore script, upload all the files and folders including the 'vendor' folder. 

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