# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns all users (as part of the bonus, this should return only users within the same organization)
* `GET /api/users/:id` - returns the user information for the user's profile and a payload of their threads and each thread's messages (including DMs)
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## Web Sockets
### User Config Channel
* Get all users in a given workspace
* Get the current users details
* Create / join / leave a workspace
* Setup a workspace
   * Get all workspace users
   * Get all workspace threads (that the current user has access too)
* Create / receive a new thread and broadcast to workspace users if applicable
* Delete a thread and broadcast to associated users
### Thread Chat Channel
* Create and receive messages for a given thread

***
## A note about channels
In hindsight, a more effective strategy for handling intra-workspace actions (e.g. creating/removing a thread, getting a workspace's users, etc.) would have been simplified, and likely more performant, by adding a third `Workspace Channel` for a few reasons: 
1. Each response would only need to be broadcast to the `workspace` channel rather than multiple `user` channels
2. Server side db queries would be substantially simplified and use fewer joins to provide requested information
3. Server side code would be more organized and easier to extend