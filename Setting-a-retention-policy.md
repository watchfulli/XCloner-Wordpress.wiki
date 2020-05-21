Having reliable backups is critical component for all website owners and maintainers. However, one must set a backup retention policy for each site that matches the considers the frequency of site updates, the availability of resources (disk space), and the cost of storage. 

To implement the policy that best matches the needs of a site, XCloner uses a flexible `Cleanup` system that can automatically delete obsolete or stale backups from your local system or from remote storage location(s).

## Add folders/containers before cleaning up 
When cleaning up, XCloner will remove any file with a `TAR` or `TGZ` file extension that exists in a storage location as long as they match the cleanup conditions (below). Because of this, you need to be careful not to store XCloner backup archives in the same location as other files. 

To use Dropbox as an example, be sure that you specify a `Dropbox prefix` when you are configuring this [remote storage location](https://github.com/watchfulli/XCloner-Wordpress/wiki/Dropbox-Storage). This will keep all your backup archives and the cleanup functions isolated to a unique location.

## Cleanup conditions
The following cleanup options are available in XCloner:
1. `Delete Backup After Remote Storage Transfer`: This will delete all local copies of a backup once they have been transferred to a remote location.
1. `Cleanup Days`: This is the maximum number of days that a file will be stored. `0` disables this feature.
1. `Cleanup by Quantity`: This is the maximum number of backup archives to retain. `0` disables this feature.
1. `Cleanup by Capacity`: This is the maximum combined file size (in megabytes) of all the backup archives together. Once this limit has been reached, the oldest backups will be deleted until the combined file size is lower than the value specified here. `0` disables this feature.
1. `Keep backups taken on days`: This is the day(s) of the month for which backups will be retained regardless of the other cleanup options such as age, quantity, and capacity. Multiple days may be listed as a comma-separated list.  `0` disables this feature.

## Example Use Cases
We recommend that all backups be stored in multiple offsite locations. For the purposes of the following examples, we will use just one example: Dropbox. 
### Brochure site (rarely updated). 
**Policy:** Weekly backups with 8-week retention. 
1. Backup frequency: Once weekly, scheduled, full-site.
1. `Delete Backup After Remote Storage Transfer`: Yes
1. `Cleanup Days`: 56
1. `Cleanup by Quantity`: 0
1. `Cleanup by Capacity` (MB): 0
1. `Keep backups taken on days`: 0
1. `Dropbox prefix`: policyname

### Small business with weekly blog/news posts
**Policy:** Daily file backups with 30-day retention, long-term monthly storage (1st of each month), and a maximum storage capacity of 2GB.
1. Backup frequency: Once daily, scheduled, full-site.
1. `Delete Backup After Remote Storage Transfer`: Yes
1. `Cleanup Days`: 30
1. `Cleanup by Quantity`: 0
1. `Cleanup by Capacity` (MB): 2000
1. `Keep backups taken on days`: 1
1. `Dropbox prefix`: policyname

### E-commerce site with 100 orders per day
**Policy 1:** Twice-daily database backups, long-term monthly storage (1st of each month), a maximum storage capacity of 2GB, and a maximum of 100 stored backups.
1. Backup frequency: Twice daily, scheduled, database only.
1. `Delete Backup After Remote Storage Transfer`: Yes
1. `Cleanup Days`: 0
1. `Cleanup by Quantity`: 100
1. `Cleanup by Capacity` (MB): 2000
1. `Keep backups taken on days`: 1
1. `Dropbox prefix`: policyname1

**Policy 2:** Daily full-site backups with 14-day retention, long-term bi-monthly storage (1st and 15th of each month), and a maximum storage capacity of 4GB.
1. Backup frequency: Once daily, scheduled, full-site.
1. `Delete Backup After Remote Storage Transfer`: Yes
1. `Cleanup Days`: 14
1. `Cleanup by Quantity`: 0
1. `Cleanup by Capacity` (MB): 4000
1. `Keep backups taken on days`: 1,15
1. `Dropbox prefix`: policyname2