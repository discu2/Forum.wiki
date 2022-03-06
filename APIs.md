## `/board`
| Action         | URI                 | Request type | Require<br>login | Required JSON field(s)                                                                                              | Others     |
| -------------- | ------------------- |:------------:|:----------------:| ------------------------------------------------------------------------------------------------------------------- | ---------- |
| Get all boards | /                   |     GET      |       Yes        |                                                                                                                     |            |
| Create board   | /                   |     POST     |       Yes        | `groupName: <string>` <br> `name: <string>` <br> `basicPermissionRoles: {strings}` <br> `moderatorRoles: {strings}` | ADMIN only |
| Delete board   | /{groupName}/{name} |    DELETE    |       Yes        |                                                                                                                     | ADMIN only |

## `/topic`
| Action         | URI        | Request type | Require<br>login | Required JSON field(s)                     | Request parameter(s)                          |
| -------------- | ---------- |:------------:|:----------------:| ------------------------------------------ | --------------------------------------------- |
| Post new topic | /{boardId} |     POST     |       Yes        | `title: <string>` <br> `content: <string>` |                                               |
| Get topics     | /{boardId} |     GET      |       Yes        |                                            | `page_size: <int>`(Optional)<br>`page: <int>` |