### Request

```
POST api/getFolderById
```

| Param | Values | Description |
| --- | --- | --- |
| `authToken` | String | The SWCT Login token provided from either `/signIn` or `/googleLogin` |
| `folderID` | String | The folder Id which you identifed earlier

### Responses

Status - `200`

```Javascript
{
    "ackValue": "SUCCESS",
    "errors": [ ],
    "message": "", 
    "folder":
    {
        // however you defined the folder object
    }
}
```

Status - `401`

```Javascript
{
    "ackValue": "FAILURE", 
    "errors": [
        {
            "errorCode": "INVALID_AUTHTOKEN",
            "errorId": 12,
            "errorMessage": "Failed to validate the token."
        }
    ],
    "message": "",
    "folders": []
}
```

Status - `404`

```Javascript
{
    "ackValue": "FAILURE", 
    "errors": [
        {
            "errorCode": "ILLEGAL_ARGUMENTS",
            "errorId": 9,
            "errorMessage": "You do not own a folder with this name"
        }
    ],
    "message": "",
    "folders": []
}
```