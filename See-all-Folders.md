### Request

```
POST api/getAllFolders
```

| Param | Values | Description |
| --- | --- | --- |
| `authToken` | String | The SWCT Login token provided from either `/signIn` or `/googleLogin` |

### Responses

Status - `200`

```Javascript
{
    "ackValue": "SUCCESS",
    "errors": [ ],
    "message": "", 
    "folders": [
        // however you defined the folder object
     ]
}
```

Status - `200`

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