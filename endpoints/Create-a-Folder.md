### Request
```
POST api/folders
```
| Param | Values | Description |
| --- | --- | --- |
| `authToken` | String | The SWCT Login token provided from either `/signIn` or `/googleLogin` |
| `action` | String | What action you are taking, in this case, it would have to be specified as `CREATE`
|  `folderName` | String | Must be a unique folder name |

### Responses

Status - `200`

```Javascript
{
    "ackValue": "SUCCESS", 
    "errors" : [ ]
}
```

Status - `400`

```Javascript
{
	 "ackValue": "FAILURE",
	 "errors": [
	 	{
			 "errorCode": "INVALID_AUTHTOKEN",
			 "errorId": 12,
			 "errorMessage": "Auth token is invalid."
		}
	 ]
}
```

Status - `400`

```Javascript
{
	 "ackValue": "FAILURE",
	 "errors": [
	 	{
			 "errorCode": "DUPLICATE_DATA",
			 "errorId": 7,
			 "errorMessage": "This folder already exists"
		}
	 ]
}
```