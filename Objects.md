# User account object
| Name | Type | Description |
| :- | :- | :- |
| `_id` | String | The user's ID. |
| `username` | String | The user's username. |
| `emailAddress` | String? | The user's email address. May be hidden depending on the user's privacy settings. |
| `permissionOverrides` | [Permission override object](#permission-override-object) | An object containing permission levels. |

# User creation response object
| Name | Type | Description |
| :- | :- | :- |
| `userID` | String | The user's account ID. |

# Permission override object
| Name | Type | Description |
| :- | :- | :- |
| Varies | Permission override object \| Number | This is either a permission level, or another permission override. |