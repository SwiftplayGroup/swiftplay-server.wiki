# Users
## Create new user
```
[POST] /users
```

Adds a new user object to the database.

### Request body
| Name | Type | Required? | Description |
| :- | :- | :- | :- |
| `emailAddress` | String (1 - 128 characters) | Yes | The user's email address. | 
| `username` | String (1 - 32 characters) | Yes | The user's username. | 
| `password` | String (1 - 128 characters) | Yes | The user's password. | 

### Response body
| Name | Type | Description |
| :- | :- | :- |
| `userID` | String | The user's account ID. |

### Status codes
| Status code | Description |
| :- | :- |
| 201 | User account created. |
| 400 | Invalid body parameters. |
| 409 | An account with a similar username is being used. Try using another username. |
| 500 | Internal server error. Try again later. |
