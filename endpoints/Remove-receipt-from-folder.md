### Request

```
POST api/folders/
```
| Param | Values | Description |
| --- | --- | --- |
| `authToken` | String | The SWCT Login token provided from either `/signIn` or `/googleLogin` |
| `action` | String | What action you are taking, in this case, it would have to be specified as `DELETE`
|  `folderName` | String | Folder where receipt being removed from |
| `receiptId` | String | Receipt ID that you wish to remove from the folder |

### Response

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
			 "errorCode": "ILLEGAL_ARGUMENTS",
			 "errorId": 9,
			 "errorMessage": "You do not own a folder with this name"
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
			 "errorCode": "ILLEGAL_ARGUMENTS",
			 "errorId": 9,
			 "errorMessage": "You do not own a receipt with this ID"
		}
	 ]
}
```