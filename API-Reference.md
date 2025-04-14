# Users
## Create a new user account
```
[POST] /users
```

Adds a new user object to the database. Returns a [user creation response object](./Objects#user-creation-response-object).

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

## Get authenticated user account
```
[GET] /user
```

Returns a [user account object](./Objects#user-account-object) containing information about the authenticated user.

### Request body
None.

### Status codes
| Status code | Description |
| :- | :- |
| 200 | User object returned. |
| 401 | User is unauthenticated. Include valid and active `account-id` and `token` headers, then try again. |
| 500 | Internal server error. Try again later. |

## Get a specific user account
```
[GET] /users/:userID
```

Returns a [user object](./Objects#user-account-object) containing information about the specified user account.

### Request body
None.

### Status codes
| Status code | Description |
| :- | :- |
| 200 | User object returned. |
| 404 | User not found. Check the user ID and try again. |
| 500 | Internal server error. Try again later. |

## Get a specific user's liked runs
```
[GET] /users/:userID/likes
```

Returns a list of [like objects](./Objects#like-object).

### Request body
None.

### Status codes
| Status code | Description |
| :- | :- |
| 200 | Like objects returned. |
| 404 | User not found. Check the user ID and try again. |
| 500 | Internal server error. Try again later. |