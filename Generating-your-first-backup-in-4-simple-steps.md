In this document we will detail the basic process of generating a complete site backup using the default settings. Follow steps A through D to complete the process.  

## Step 1. Specify backup options.
1. Log in to the backend of your WordPress site. From the left menu, select `Site Backup > Generate Backup`. 
1. Review the default backup name. The following shortcodes may be used to dynamically modify the name:
   1. `[time]`: Use this shortcode to include the time the backup was performed.
   1. `[domain]`: Use this shortcode to include the domain where the backup was performed.
   1. `[hostname]`: Use this shortcode to include the hostname where the backup was performed. This is often reported as the IP Address of the server.
1. Review the `Send Email Notification To` field. By default the `Administration Email Address` from the site settings is used but you may enter any valid Email address.
1. Click the `Next` button at the bottom of the page.

![Generate backup options.](https://user-images.githubusercontent.com/3446372/83665307-da9fc980-a590-11ea-81ca-a0a4c58d548d.png)

## Step 2. Choose a database(s).
1. Select the database(s) you would like to **include** in the backup archive. The database used for your WordPress site is pre-selected, but additional databases will be shown if they are available.
1. You may also click the small triangular icon next to each database name to view the database tables in each database (only recommended for advanced users). All of the tables in the site database are pre-selected. All of the selected tables will be **included** in the backup archive. 
1. Click the `Next` button at the bottom of the page.

![Database Options](https://user-images.githubusercontent.com/3446372/82135410-21877400-97c8-11ea-80b9-771694276f71.png)

## Step 3. Exclude files if needed.
1. By default, all of the files and folders in the root of your website's filesystem will be **included** in the backup archive. To exclude any files and/or folders, select them here (only recommended for advanced users). 
1. Click the `Next` button at the bottom of the page.

![Files Options](https://user-images.githubusercontent.com/3446372/82135411-22200a80-97c8-11ea-9573-f6aa6fca2798.png)

## Step 4. Generate the backup
1. Click the `Start Backup` button. Each step of creating the backup archive will be displayed.  
1. When the backup process is finished, a `Backup done.` message will appear. Congratulations, your first backup is complete!

![Completed Backup](https://user-images.githubusercontent.com/3446372/82135412-22b8a100-97c8-11ea-9ea8-d2868f4c5e78.png)