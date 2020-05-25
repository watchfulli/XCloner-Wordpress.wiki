As the name suggests, XCloner was designed to clone a website from one location to another. This includes the following scenarios:

* Restoring a site from your local/staging environment to a live/production site. 
* Restoring a site from your live/production site to a local/staging environment. 
* Restoring a site from one live site to another live site. 

We refer to all of these types of restorations as `remote restore` since the `local` backup archive (on the source website) is sent to a `remote` second site (the target website).

# Why use remote restore?
The main advantage of using a remote restore is that the entire site and database can be restored. Contrast this to local restores where [only some files/folders can be restored[(https://github.com/watchfulli/XCloner-Wordpress/wiki/Restoring-a-backup-locally). 

# Step A. Prepare the remote site
To complete a remote restore, you will need the following details:
1. URL to the remote site. If the remote site is a local development environment on your PC, you can use a free dynamic DNS service to create a publicly-accessible URL. 
2. FTP credentials for the remote site or another way to access the remote file system (e.g. `file manager` in cPanel).
3. Database credentials and host information for the remote site.

A working WordPress website is not required.

# Step B. Create a local backup
Before proceeding, you will need an XCloner backup on the local website.