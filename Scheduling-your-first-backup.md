XCloner makes use of the powerful `wp_cron` system in WordPress to schedule backups. 

To schedule your first backup:
1. Complete the process to generate a backup as [described elsewhere](https://github.com/watchfulli/XCloner-Wordpress/wiki/Generating-your-first-backup-in-4-simple-steps). 
1. Once the backup is generated, click the `Schedule Backup` tab at the top of the screen. 
1. Complete all of the fields:
   1. `Schedule Name`: Use a short and clear name.
   1. `Schedule Backup To Start On`: Set the date for the first scheduled backup to be created.
   1. `At`: Set the time of day for the first scheduled backup to be created.
   1. `Schedule Frequency`: Set the frequency at which the the scheduled backups will repeat. Keep in mind that:
      1. Each backup requires system resources like disk space and CPU cycles. Take care not to delete your system of resources by creating backups too frequently.
      1. Daily backups are common for sites that are not updated frequently or that have low traffic. 
      1. Backups will continue indefinitely until the schedule is cancelled. 
   1. `Send to remote storage`: New users may want to set this to `none` until they have configured a remote location to store the backup archives.
1. Click the `Submit` button at the bottom to save the schedule. You can manage this schedule by clicking `Site Backup > Scheduled Backups` in the WordPress menu on the left. 

![Scheduling a backup](https://user-images.githubusercontent.com/3446372/82148955-101b8780-981b-11ea-8860-639a65662fb0.png)