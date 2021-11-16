# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information for the user's profile and a payload of their threads (including DMs)
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `messages`
* `POST /api/messages` - creates a new message
* `DELETE /api/messages/:id` - deletes a message
* `PATCH /api/messages/:id` - updates a message
### `threads`
* `GET /api/threads/:id` - returns a thread and all of the associated messages
* `POST /api/threads` - creates a new thread
* `DELETE /api/threads/:id` - deletes a thread and all of the associated messages
* `PATCH /api/threads/:id` - update a threads details (e.g. name and type)

Note: `GET` is excluded from `messages` because messages will be included as part of the `thread` payload.
