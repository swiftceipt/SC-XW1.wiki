### Request

```
PATCH /folders/
```
| Param | Values | Description |
| --- | --- | --- |
| `authToken` | String | The SWCT Login token provided from either `/signIn` or `/googleLogin` |
|  `folderName` | String | Must be a unique folder name |
| `receiptId` | String | Receipt ID that you wish to place in the folder |

### Response

Status - `200`

```Javascript
{
    "ackValue": "SUCCESS", 
    "errors" : [ ]
}
```