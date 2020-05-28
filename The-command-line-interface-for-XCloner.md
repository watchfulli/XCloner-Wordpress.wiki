XCloner includes a simple command-line interface (CLI). Currently, the XCloner CLI has a single purpose: to allow backups to be taken from the command line.

Using the CLI you can easily create backups from the command line or schedule custom backups using the `crontask` feature on your server. 

# Advantages
The advantages of using the XCloner CLI include:
1. Creating backups without having to log into the website backend.
1. Create custom backup schedules by launching CLI commands via `crontask`. 
1. Complete tasks more quickly. Backups stored locally and performed via command line can be completed up to 6-times faster than those performed in the website backend (up to 4-times faster for backups stored remotely). 

# Usage
`path/to/php [path/to/xcloner/plugin/]xcloner.php [options]`

## Options
`-h` Display help

`-p <profile name>` Specify the backup profile name or ID

`-v`   Verbose output

# Examples
1. Backup using `profile ID 2` in verbose mode:

   `php ~/public_html/wp-content/plugins/xcloner-backup-and-restore/xcloner.php -p 2 -v`

2. Backup using profile `weekly backup` in non-verbose mode:

   `php ~/public_html/wp-content/plugins/xcloner-backup-and-restore/xcloner.php -p "weekly backup"`

3. Display CLI help:

   `php ~/public_html/wp-content/plugins/xcloner-backup-and-restore/xcloner.php -h`