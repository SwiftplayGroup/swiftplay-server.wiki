# Users
## Create new user
```
[POST] /users
```

Adds a new user object to the database. Returns a [user creation response object](./Objects.md#user-creation-response-object).

### Request body
| Name | Type | Required? | Description |
| :- | :- | :- | :- |
| `emailAddress` | String (1 - 128 characters) | Yes | The user's email address. | 
| `username` | String (1 - 32 characters) | Yes | The user's username. | 
| `password` | String (1 - 128 characters) | Yes | The user's password. | 

### Status codes
| Status code | Description |
| :- | :- |
| 201 | User account created. |
| 400 | Invalid body parameters. |
| 409 | An account with a similar username is being used. Try using another username. |
| 500 | Internal server error. Try again later. |

## Get authenticated user
```
[GET] /user
```

Returns a [user object](./Objects.md#objects) containing information about the authenticated user.

### Request body
None.

### Status codes
| Status code | Description |
| :- | :- |
| 200 | User object returned. |
| 401 | User is unauthenticated. Include valid and active `account-id` and `token` headers, then try again. |
| 500 | Internal server error. Try again later. |
