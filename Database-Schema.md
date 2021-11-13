# Database Schema
## ERD
An ERD of the Dispatch database can be found, [here](https://lucid.app/lucidchart/d0be8611-f17b-48f5-ad22-d2e0f44068f5/edit?viewport_loc=-105%2C-59%2C1952%2C1479%2C0_0&invitationId=inv_31ffd041-1c17-4595-a33f-4efdcfba8085)
## Detail
### `users`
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

### `user_threads`
A join table between `users` and the `threads` they have access to. A user may have access to many `threads`, and a thread may have many `users`.
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `thread_id`  | integer   | not null, indexed     |
* index on `user_id` --> the foreign key referencing the `users` table
* index on `thread_id` --> the foreign key referencing the `threads` table
* index on `[user_id, thread_id], unique: true` --> A user can only belong to a thread once at a time

### `threads`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `is_thread`  | boolean   | not null              |
* index on `name, unique: true`
* `is_thread` is used to define the thread as a DM or as an actual thread. Display will change accordingly.

### `messages`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `message`     | text      | not null, indexed     |
| `sender_id`   | integer   | not null, indexed     |
| `thread_id`  | integer   | not null, indexed     |
* index on `sender_id` --> the foreign key referencing the `users` table
* index on `thread_id` --> the foreign key referencing the `threads` table

## Bonus
Adding `organizations` will also require referencing the and organizations id in the `threads` table to establish a relationship.
### `organizations`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `org_name`     | string    | not null, indexed, unique |
| `display_name` | string    | not null                  |
* index on `org_name, unique: true`

### `user_organizations`
A join table to allow users to belong to many organizations and organizations to have many members.
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `org_id`      | integer   | not null, indexed     |
| `user_id`     | integer   | not null, indexed     |
* index on `org_id`
* index on `user_id`