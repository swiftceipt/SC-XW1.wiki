# Create a new folder

### Request
```
POST api/folders
```
| Param | Values | Description |
| --- | --- | --- |
| `authToken` | String | The SWCT Login token provided from either `/signIn` or `/googleLogin` |
|  `folderName` | String | Must be a unique folder name |

### Responses

Status - `200`

```Javascript
{
    "ackValue": "SUCCESS", 
    "errors" : [ ], 
    "message" : ""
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
	 ],
	 "message": "",
	 "parse_email": "",
	 ".rst_name": "",
	 "last_name": "",
	 "email": ""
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
	 ],
	 "message": "",
	 "parse_email": "",
	 ".rst_name": "",
	 "last_name": "",
	 "email": ""
}
```