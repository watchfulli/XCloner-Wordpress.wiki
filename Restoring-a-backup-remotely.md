As the name suggests, XCloner was designed to clone a website from one location to another. This includes the following scenarios:

* Restoring a site from your local/staging environment to a live/production site. 
* Restoring a site from your live/production site to a local/staging environment. 
* Restoring a site from one live site to another live site. 

We refer to all of these types of restorations as `remote restore` since the `local` backup archive (on the source website) is sent to a `remote` second site (the target website).

# Why use remote restore?
The main advantage of using a remote restore is that the entire site and database can be restored. Contrast this to local restores where [only some files/folders can be restored[(https://github.com/watchfulli/XCloner-Wordpress/wiki/Restoring-a-backup-locally). 

# Step A. Prepare the remote site
To complete a remote restore, you will need the following details:

1. The URL to the remote site. If the remote site is a local development environment on your PC, you can use a free dynamic DNS service to create a publicly-accessible URL. 

1. FTP credentials for the remote site or another way to access the remote file system (e.g. `file manager` in cPanel).

1. Database credentials and host information for the remote site.

A working WordPress website is not required at the remote site/host.

# Step B. Create a local backup
Before proceeding, you will need an XCloner backup on the local website.

To familiarize yourself with the remote restoration process, we recommended generating a full site backup as described in the [Creating your first backup](https://github.com/watchfulli/XCloner-Wordpress/wiki/Generating-your-first-backup-in-4-simple-steps) documentation.

# Step C. Connect the local and remote sites
Before we can perform the remote restore, we need to connect the local and remote sites. This is accomplished by downloading a secure copy of the restore script from the local site and then uploading the script to the remote site. 

1. Log in to the backend of your WordPress site. From the left menu, select `Site Backup > Restore Backup`. 

1. In Step 2 of instructions, locate and click the link to download the restore script (see below). When prompted, save the `xcloner-restore.tgz` file to your PC.

1. On your PC, extract the `xcloner-restore.tgz` file. Upload the following files to the root of your remote site:
   1. `xcloner_restore.php`
   1. `vendor.phar`

1. Check that `xcloner_restore.php` is publicly accessible by loading the file URL in your browser. For example: `https://domain.com/xcloner_restore.php`. The following message should be displayed in your browser: `{"status":"404","statusText":"Could not run restore script, sent HASH is empty!","error":true,"message":"Could not run restore script, sent HASH is empty!"}`. **Although this message looks like an error, it is part of our security features to help reduce unauthorized site restorations.**

1. Return to the backend of the local WordPress site where you downloaded the restore script. Enter the xcloner_restore.php URL in the `Step 6` field and click the `Check Connection` button. If the connection is working well, you will see the `Upload Local Backup Archive To Target Host` dialog.

![Check connection to remote site](https://user-images.githubusercontent.com/3446372/82828355-79804380-9e76-11ea-9c91-22d72ebdec3c.png)

1. In the `Upload Local Backup Archive To Target Host` dialog, choose the backup you wish to restore and click the `Upload` button. 
![Upload a backup](https://user-images.githubusercontent.com/3446372/82830277-df6eca00-9e7a-11ea-9b5f-013c846518cb.png)

1. When the upload progress indicator displays the `Done` message, select the `Skip Next` button to proceed to the files and database restoration step.

# Step D. Restore files & database

1. On the `Restore Files Backup Available On Target Location` dialog the uploaded backup from the prior step should be pre-selected. Verify the name and date of the backup. If no backups are available, return to Step C, above. 

1. Verify the `Restore Target Path`. This is the absolute path of the remote website. 

1. Choose the files you wish to restore: 
   1.  `Restore All Files`: Restore all the files in the selected backup archive. 
   1. `Only wp-content`: Restore the files in the `wp-content` folder.
   1. `Only Plugins`: Restore the files in the `wp-content/plugins` folder.
   1. `Only Uploads`: Restore the files in the `wp-content/uploads` folder.
   1. `Only Themes`: Restore the files in the `wp-content/themes` folder.

1. Click the `Restore` button.
![Restore files remotely](https://user-images.githubusercontent.com/3446372/82832732-9110f980-9e81-11ea-8647-c6c1277dace5.png)

1. When the progress indicator displays the `Done` message, click the `Skip Next` button to display the `Restore Target Database` dialog.

1. Review the database connection details and ensure that:
   1. The desired database backup is selected. 
   1. The `Source Home Url` matches the local site. 
   1. The `Target Home Url` matches the remote site.
   1. Accurate credentials are supplied for the remote database. **Tip:** Target host name is often `localhost`. 
![Remote database details](https://user-images.githubusercontent.com/3446372/82837061-a9871100-9e8d-11ea-9fb1-dd507590f396.png)

1. Click the `Restore` button to restore the database.

1. When the progress indicator displays the `Done` message, click the `Skip Next` button to display the `Finishing up` dialog.

1. Click the `Finish` button to complete the restore process. The default `Finishing Up` parameters can be left untouched, but we recommend that you enable the `Delete Restore Script` parameter.
![Finish the restore process](https://user-images.githubusercontent.com/3446372/82840728-48653a80-9e99-11ea-8b9e-1948c4976a52.png)