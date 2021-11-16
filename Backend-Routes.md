# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns all users (- as part of the bonus, this should return only users within the same organization -)
* `GET /api/users/:id` - returns the user information for the user's profile and a payload of their threads and each thread's messages (including DMs)
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `messages`
* `POST /api/messages` - creates a new message
* `DELETE /api/messages/:id` - deletes a message
* `PATCH /api/messages/:id` - updates a message
### `threads`
* `POST /api/threads` - creates a new thread
* `DELETE /api/threads/:id` - deletes a thread and all of the associated messages
* `PATCH /api/threads/:id` - update a threads details (e.g. name and type)

Note: `GET` is excluded from `messages` and `threads` because both will be included as part of the `user` payload.