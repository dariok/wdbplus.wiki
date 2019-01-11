# rest-anno.xql

|Endpoint|Method|Data Type|Data schema|action|
|--|--|--|--|--|
|**/edoc/anno/{$fileID}**|GET|JSON| - |get all private annotations for the currently logged in user and all public annotations for the file identified by `$fileID`.|
|**/edoc/anno/{$fileID}** | POST | JSON | array: **from**, to, **text** | post one full text annotation for the file identified by `$fileID`.|
|**/edoc/anno/{$fileID}/word**|POST|JSON|array: **ID**, **job**, **text**|change the token with the given ID. job may be one of `edit`|