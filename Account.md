
# `/account`
| Action           | Endpoint              | Request Type | Required JSON field(s)                                               | Others                                        |
|:---------------- |:---------------- |:------------:|:-------------------------------------------------------------------- | --------------------------------------------- |
| Register         | `/register`      |     POST     | `username: <string>` <br> `mail: <string>` <br> `password: <string>` |                                               |
| Login            | `/login`          |     POST     | `username: <string>` <br> `password: <string>`                       | `username` also allows email                  | 
| New access token | `/refresh_token` |     GET      | -                                                                    | Require refresh token in Authorization header |