# /board
| Action         |  Type  | Endpoint                 | Require login | Require JSON Body | Others     |
| -------------- |:------:| ------------------- |:-------------:|:-----------------:| ---------- |
| Get all boards |  GET   | /                   |      Yes      |         -         | -          | 
| Create a board   |  POST  | /                   |      Yes      |        Yes        | ADMIN only |
| Delete a board   | DELETE | /{groupName}/{name} |      Yes      |         -         | ADMIN only |

## Get all board
And she'll response a JSON list like:
```json=
[
    {
        "id": "621f92302ce1ed072d1e037b",
        "name": "Default Board",
        "groupName": "Default Group",
        "permissions": {
            "access": [
                "DEFAULT"
            ],
            "post": [
                "DEFAULT"
            ],
            "reply": [
                "DEFAULT"
            ],
            "comment": [
                "DEFAULT"
            ],
            "edit": [
                "DEFAULT"
            ]
        }
    },
    {
        "id": "622a019725dac534959c4bee",
        "name": "The lovely board",
        "groupName": "My lovely group",
        "permissions": {
            "access": [
                "DEFAULT"
            ],
            "post": [
                "DEFAULT"
            ],
            "reply": [
                "DEFAULT"
            ],
            "comment": [
                "DEFAULT"
            ],
            "edit": [
                "DEFAULT"
            ]
        }
    },
    {...
    }
]
```

- `id`: An String UUID of a board
- `name`: The display name of a board
- `groupName`: This is a String field that helps front-end to display the borad page organized
- `permissions` A Map(Dictionary) with permission info 

## Create a board
Example request body: 
```json=
{
    "groupName": "My lovely group",
    "name": "The lovely board",
    "basicPermissionRoles": ["DEFAULT"],
    "moderatorRoles": []
}
```

- `basicPermissionRoles` should not be an empty list. If you some how decide to leave it empty it'll use `DEFAULT` role automatically.

- The boards that used same `groupName` usually get display as a group of boards in front-end

---

# /topic
| Action         | Type | URI        | Require login | Require JSON Body | Others          |
| -------------- |:----:| ---------- |:-------------:|:-----------------:| --------------- |
| Get topics     | GET  | /{boardId} |      Yes      |         -         | Need parameters | 
| Post new topic | POST | /{boardId} |      Yes      |        Yes        | -               |

## Get topics

To get the topics in a board you'll have to know boardId of the board from `/board` API first.

Because there could be thousands of topics in a board so this GET interface require `page` as parameter and there's another optional parameter called `page_size` to customize the page size. By default the `page_size` is `30`.

For example, if you send a GET request to `http://api.your.site/topic/621f92302ce1ed072d1e037b?page=1` you'll recive something like this: 
```json=
[
    {
        "id": "621f93172ce1ed072d1e0384",
        "boardId": "621f92302ce1ed072d1e037b",
        "ownerId": "621f92442ce1ed072d1e037c",
        "username": "test1",
        "title": "Rules of the board",
        "lastPosterId": "621f92442ce1ed072d1e037c",
        "lastPosterUsername": "admin123",
        "createTime": 1646236439922,
        "lastPostTime": 1646236439922,
        "pinnedOrder": 2
    },
    {
        "id": "621f93182ce1ed072d1e0388",
        "boardId": "621f92302ce1ed072d1e037b",
        "ownerId": "621f92442ce1ed072d1e037c",
        "username": "test1",
        "title": "How not to write API document",
        "lastPosterId": "621f92442ce1ed072d1e037c",
        "lastPosterUsername": "test1",
        "createTime": 1646236440655,
        "lastPostTime": 1746236440655,
        "pinnedOrder": 0
    },
    {...
    }
]
```
- `id`: UUID of the topic.
- `boardId`: UUID of the board that contains this topic.
- `ownerId`: UUID of the account(user) post this topic.
- `username`: Username of the account(user) post this topic.
- `title`: Title of the topic.
- `lastPosterId`: UUID of the last account(user) that post(reply) to the topic.
- `lastPosterUsername`: Username of the last account(user) that post(reply) to the topic.
- `createTime`: Timestamp of topic create.
- `lastPostTime`: Timestamp of last post(reply) to the topic.
- `pinnedOrder`: If this field is not equals to `0` means the topic is pinned.
- Pinned topics are order by `pinnedOrder` descending, others are order by `lastPostTime` descending after pinned topcis.

## Post new topic
*WIP*

---

# /post
| Action               | Type | URI        | Require login | Require JSON Body | Others          |
| -------------------- |:----:| ---------- |:-------------:|:-----------------:| --------------- |
| Get posts in a topic | GET  | /          |      Yes      |         -         | Need parameters |
| Post a reply         | POST | /{topicId} |      Yes      |        Yes        | -               |
| Edit a post          | PUT  | /{topicId} |      Yes      |        Yes        | -               | 

## Get posts in a topic
*WIP*

## Post a reply
*WIP*

## Edit a post
*WIP*

---