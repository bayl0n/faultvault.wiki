## Schemas

### Faults

| name | column type |
|---|---|
| id | primary key |
| user_id | foreign key|
| title | varchar(70) |
| description | longText |
| status | enum `open`, `in_progress`, `todo`, `closed`, `resolved` `abandoned`, `backlog` |
| priority | enum `lowest`, `low`, `medium`, `high`, `highest` |
| timestamps | timestamp |

### Projects

| name | column type |
|---|---|
| id | primary key |
| user_id | foreign key |
| title | varchar(255) |
| description | longText |
| timestamps | timestamp |