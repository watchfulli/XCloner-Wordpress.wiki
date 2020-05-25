As the name suggests, XCloner was designed to clone a website from one location to another. This includes the following scenarios:

* Restoring a site from your local/staging environment to a live/production site. 
* Restoring a site from your live/production site to a local/staging environment. 
* Restoring a site from one live site to another live site. 

We refer to all of these types of restorations as `remote restore` since the `local` backup archive (on the source website) is sent to a `remote` second site (the target website).

# Remote restore advantages
The main advantage of using a remote restore is that the entire site and database can be restored. Contrast this to local restores where [only some files/folders can be restored[(https://github.com/watchfulli/XCloner-Wordpress/wiki/Restoring-a-backup-locally). 