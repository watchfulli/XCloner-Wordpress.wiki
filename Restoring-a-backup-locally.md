A common use of XCloner is to restore a website to a previous state using an existing backup. This process is called a `local restore`.

A local restore is commonly used to rollback unwanted changes in a quick and easy way. This situation commonly occurs when testing new plugins, reconfiguring themes, or making a lot of content and menu changes. 

# Step A. Create a backup
Before proceeding, you will need an XCloner backup.

To familiarize yourself with the restoration process, we recommended generating a full site backup as described in the [Creating your first backup](https://github.com/watchfulli/XCloner-Wordpress/wiki/Generating-your-first-backup-in-4-simple-steps) documentation.

# Step B. Restore files & database
1. Log in to the backend of your WordPress site. From the left menu, select `Site Backup > Restore Backup`. 
1. Click the `Check Connection` button to open the `Restore Files` dialog. 
1. Select a backup archive from the `Restore Backup Archive` dropdown. If no backups are available, return to Step A, above. 
1. Choose the files you wish to restore (`Restore All File` is not an option when performing a local restore): 
   1. `Only wp-content`: Restore the files in the `wp-content` folder.
   1. `Only Plugins`: Restore the files in the `wp-content/plugins` folder.
   1. `Only Uploads`: Restore the files in the `wp-content/uploads` folder.
   1. `Only Themes`: Restore the files in the `wp-content/themes` folder.
![Select the files to restore](https://user-images.githubusercontent.com/3446372/82689487-290fa880-9c20-11ea-803e-db11d86830a2.png)
1. Click the `Restore` button.
1. When the progress indicator displays the `Done` message, select the `Only Database Backup` option. Click the `Restore` button again to extract the database.
1. sss
click the `Skip Next` button to display the `Restore Database` dialog.

1. Since you are only restoring files, in this step, click `Skip Next` button to display the `Finishing Up` dialog. 
1. Click the `Finish` button to complete the restore process. The default `Finishing Up` parameters can be left untouched.
