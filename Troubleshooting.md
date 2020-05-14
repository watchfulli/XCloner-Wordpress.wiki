# Dropbox issues
## invalid_access_token when uploading
### Observed Behavior
When uploading, an `invalid_access_token` error is displayed. The full error message may look like this: `
Client error: `POST https://content.dropboxapi.com/2/files/upload` resulted in a `401 invalid_access_token/.` response: {"error_summary": "invalid_access_token/.", "error": {".tag": "invalid_access_token"}}`
### Possible Causes
1. Wrong `Access Token` entered in the Dropbox settings in XCloner.
1. Manually deleting or renaming the `App` folder at Dropbox.
### Solutions
1. Re-enter the `Access Token` in the Dropbox settings in XCloner.
1. Create a new `App` in Dropbox and configure XCloner per the [Dropbox Storage documentation](https://github.com/watchfulli/XCloner-Wordpress/wiki/Dropbox-Storage).