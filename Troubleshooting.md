# Dropbox issues
## `invalid_access_token` when uploading
### Observed Behavior
When uploading, an `invalid_access_token` error is displayed. The full error message may look like this:
```
Client error: `POST https://content.dropboxapi.com/2/files/upload` resulted in a `401 invalid_access_token/.` response: {"error_summary": "invalid_access_token/.", "error": {".tag": "invalid_access_token"}}
```