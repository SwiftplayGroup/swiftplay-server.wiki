# Users
## Create new user
```
[POST] /users
```

Adds a new user object to the database.

### Request body
| Name | Type | Value | Required? |
| :- | :- | :- | :- |
| `emailAddress` | String (1 - 128 characters) | The user's email address. | Yes |
| `username` | String (1 - 32 characters) | The user's username. | Yes |
| `password` | String (1 - 128 characters) | The user's password. | Yes |

### Response body
| Name | Type | Value |
| :- | :- | :- |
| `userID` | String | The user's account ID. |

### Status codes
| Status code | Message |
| :- | :- |
| 201 | User account created. |
| 400 | Invalid body parameters. |
| 409 | An account with a similar username is being used. Try using another username. |
| 500 | Internal server error. Try again later. |
