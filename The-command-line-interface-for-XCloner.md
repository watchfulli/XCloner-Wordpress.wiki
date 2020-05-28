XCloner includes a simple command-line interface (CLI). Currently, the XCloner CLI has a single purpose: to allow backups to be taken from the command line.

Using the CLI you can quickly create backups or schedule custom schedules using the `crontask` feature on your server.  

# Usage
`path/to/php [path/to/xcloner/plugin/]xcloner.php [options]`

## Options
`-h` Display help

`-p <profile name>` Specify the backup profile name or ID

`-v`   Verbose output

# Examples
1. Backup using profile ID 2 in verbose mode:

   `php ~/public_html/wp-content/plugins/xcloner-backup-and-restore/xcloner.php -p 2 -v`

2. Backup using profile `weekly backup` in non-verbose mode:

   `php ~/public_html/wp-content/plugins/xcloner-backup-and-restore/xcloner.php -p "weekly backup"`

3. Display CLI help:

   `php ~/public_html/wp-content/plugins/xcloner-backup-and-restore/xcloner.php -h`