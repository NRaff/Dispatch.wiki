# Database Schema
## ERD
An ERD of the Dispatch database can be found, [here](https://lucid.app/lucidchart/d0be8611-f17b-48f5-ad22-d2e0f44068f5/edit?viewport_loc=-105%2C-59%2C1952%2C1479%2C0_0&invitationId=inv_31ffd041-1c17-4595-a33f-4efdcfba8085)
## Detail
### `Organizations`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `org_name`     | string    | not null, indexed, unique |
| `display_name` | string    | not null                  |
* index on `org_name, unique: true`

### `User Organizations`
A join table to allow users to belong to many organizations and organizations to have many members.
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `org_id`      | integer   | not null, indexed     |
| `user_id`     | integer   | not null, indexed     |
* index on `org_id`
* index on `user_id`

### `Users`
| **column name** | **data type**  | **details**                   |
|-----------------|------------|---------------------------|
| `id`              | integer    | not null, primary key     |
| `username`        | string     | not null, indexed, unique |
| `email`           | string     | not null, indexed, unique |
| `display_name`    | string     | not null                  |
| `session_token`   | string     | not null, indexed, unique |
| `password_digest` | string     | not null                  |
| `profile_img`     | attachment |                           |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `User Channels`
A join table between users and the channels they belong to. A user may belong to many channels, and a channel may have many users.
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `channel_id`  | integer   | not null, indexed     |
* index on `user_id`
* index on `channel_id`
* index on `[user_id, channel_id], unique: true` --> A user can only belong to a channel once at a time

### `Channels`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `is_private`  | boolean   | not null              |
| `is_channel`  | boolean   | not null              |
| `org_id`      | integer   | not null              |
* index on `name, unique: true`
* index on `org_id`
* `is_channel` is used to define the channel as a DM or as an actual channel. Display will change accordingly.

### `Messages`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `message`     | text      | not null, indexed     |
| `sender_id`   | integer   | not null, indexed     |
| `channel_id`  | integer   | not null, indexed     |
* index on `sender_id`
* index on `channel_id`