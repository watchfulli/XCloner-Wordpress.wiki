Microsoft Azure Blob can be used as a remote destination for XCloner. Follow the steps below to configure an Azure Blob in XCloner.

## Step 1 — Create an Azure Storage account.
1. Login to your Microsoft account and visit the [Create Storage](https://portal.azure.com/#create/Microsoft.StorageAccount-ARM) area.
1. Select a `Subscription` and `Resource Group`.
1. Complete the following fields in the `Instance details` area:
   1. `Storage Account Name`: unique_account_name. **Make note of the account name for use below. **
   1. `Location`: The server physically closest to the server hosting your website is usually the best choice. 
   1. `Performance`: Standard.
   1. `Account Kind`: StorageV2
   1. `Replication`: Locally-redundant storage
   1. `Access Tier`: Cool
1. Click the `Review + create` button at the lower-left.
1. Wait for the `Validation passed` message to appear then click the `Create` button at the lower-left.
1. Wait until you see the `Your deployment is complete` message, then click the `Go to resource` button.

![Azure Storage settings](https://user-images.githubusercontent.com/3446372/81992489-2d790780-9609-11ea-9e0c-e185d63eb552.png)

## Step 2 — Create a new storage container
1. If you completed the steps above properly, you should now be viewing the storage account resource you created above. If not, you can navigate to the resource from the [Azure Portal[(https://portal.azure.com/#home). From the portal click `Storage Accounts > unique_account_name` (see Step 1).
1. Click the `Containers` link in the vertical menu in the `Blob service` area.
1. Click the `+Container` button at the top of the screen. Complete the following fields:
   1. `Name`: your_container_name. **Make note of the container name for use below.**
   1. `Public access level`: Private
1. Click the `Create` button at the bottom-right.
.
## Step3 — Locate API Key for container access
1. As above, navigate to the resource you created in Step 1 from the [Azure Portal[(https://portal.azure.com/#home). From the portal click `Storage Accounts > unique_account_name` (see Step 1).
1. Click the `Access keys` link in the vertical menu in the `Settings` area.
1. **Make note of one of the two keys provided for use below.**

## Step 4 — Configure XCloner
1. Log in to the backend of your WordPress site. From the left menu, select `Site Backup > Remote Storage`. 
1. Select `Dropbox Storage` and enter the `Access Token` and `App Secret` noted in Step 2, above. 
1. (Optional) Specify a `Dropbox Prefix`. This will be the sub-folder where your backups are stored. If left blank, backups will be stored in the root folder of the Dropbox app (see Step 1, above). 
1. (Optional) Specify the `Cleanup Days`, the maximum number of days that a file will be stored on Dropbox. `0` disables this feature (files will not be removed based on age).
1. (Optional) Specify the `Cleanup by Quantity`, the maximum number of backup archives to keep on the sever. `0` disables this feature (files will not be removed based the number of files).
1. (Optional) Specify the `Cleanup by Capacity`, the maximum combined file size (in megabytes) of all the backup archives together. Once this limit has been reached, the oldest backups will be deleted until the combined file size is lower than the value specified here. `0` disables this feature (files will not be removed based capacity).
1. (Optional) Specify the `Keep backups taken on days`, the day(s) of the month for which backups will be retained regardless of the other cleanup options such as age, quantity, and capacity. For example, entering `1` here will retain all backups created on the 1st day of each month. Multiple days may be listed as a comma-separated list.  `0` disables this feature (files will not be retained based on the date the backup was created).
1. Click the `Verify` button to test the settings. If your `App secret` and `Access Token` are valid, you will see a `Dropbox connection is valid.` message at the top of the page. 
1. Click the `Save Settings` button to complete Dropbox Configuration.

![Dropbox settings in XCloner](https://user-images.githubusercontent.com/3446372/81959927-d3ab1a00-95d5-11ea-9ecb-62cd640e16bd.png)

## Storing backup archives on Dropbox
Once XCloner has been configured for remote backup storage at Dropbox, backup archives may be transferred to Dropbox in three ways:
1. When manually generating a backup, click the `Send backup to remote storage` button once the backup process is complete:
![Upload backup after manual archive creation](https://user-images.githubusercontent.com/3446372/81960536-b62a8000-95d6-11ea-8c81-8482006c7654.png)
1. When scheduling a backup, select `Dropbox` from the `Sent to Remote Storage` dropdown:
![Upload backup after scheduled backup completes](https://user-images.githubusercontent.com/3446372/81960711-fc7fdf00-95d6-11ea-948a-23f830783308.png)
1. In the `Manage Backups` area click the `Send backup to remote storage` button:
![screely-1589474277071](https://user-images.githubusercontent.com/3446372/81960980-5f717600-95d7-11ea-9c32-cb649acfeef0.png)

Uploaded files can then be viewed on Dropbox.com or any remote file client with Dropbox support: 
![File list in Dropbox](https://user-images.githubusercontent.com/3446372/81963329-8e3d1b80-95da-11ea-85a1-094f918bee2a.png)