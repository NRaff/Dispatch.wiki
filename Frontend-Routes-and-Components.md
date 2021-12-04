# Frontend Routes and Components
## Unauthenticated
* `/`
   * `Welcome`
* `/login`
   * `SessionForm`
* `/signup`
   * `NewUserForm`
## Authenticated
* `/`
   * `Notification Container`
   * `Top Navigation Container`
   * `Main App`
      * `Workspace Container`
* `/join-workspace`
   * `Workspace Join Container`
* `/create-workspace`
   * `Workspace Create Container`
* `/wsp/:workspace`
   * `Threads Container`
   * `Messages Area`
* `/wsp/:workspace/info`
   * `Workspace Info`
* `/wsp/:workspace/new/:thread`
   * `ThreadInviteContainer`