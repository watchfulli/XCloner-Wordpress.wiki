Having reliable backups is critical component for all website owners and maintainers. However, one must set a backup retention policy for each site that matches the considers the frequency of site updates, the availability of resources (disk space), and the cost of storage. 

To implement the policy that best matches the needs of a site, XCloner uses a flexible `Cleanup` system that can automatically delete obsolete or stale backups from your local system or from remote storage location(s).

## Add folders/containers before cleaning up 
When cleaning up, XCloner will remove any TAR/TGZ file that exists in a storage location as long as they match the cleanup conditions (below). Because of this, you need to be careful not to store XCloner backup archives in the same location as other files. 

To use Dropbox as an example, be sure that you specify a 

## Cleanup Options
The following cleanup options are 
1. (Optional) (Recommended) Specify a `Dropbox Prefix`. This will be the sub-folder where your backups are stored. If left blank, backups will be stored in the root folder of the Dropbox app (see Step 1, above). 
1. (Optional) Specify the `Cleanup Days`, the maximum number of days that a file will be stored on Dropbox. `0` disables this feature (files will not be removed based on age).
1. (Optional) Specify the `Cleanup by Quantity`, the maximum number of backup archives to keep on the sever. `0` disables this feature (files will not be removed based the number of files).
1. (Optional) Specify the `Cleanup by Capacity`, the maximum combined file size (in megabytes) of all the backup archives together. Once this limit has been reached, the oldest backups will be deleted until the combined file size is lower than the value specified here. `0` disables this feature (files will not be removed based capacity).
1. (Optional) Specify the `Keep backups taken on days`, the day(s) of the month for which backups will be retained regardless of the other cleanup options such as age, quantity, and capacity. For example, entering `1` here will retain all backups created on the 1st day of each month. Multiple days may be listed as a comma-separated list.  `0` disables this feature (files will not be retained based on the date the backup was created).
