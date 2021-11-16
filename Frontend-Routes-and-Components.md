# Frontend Routes and Components
* `/`
   * `Welcome`
* `/login`
   * `SessionForm`
* `/signup`
   * `NewUserForm`
* `/threads`
   * `ThreadNavIndex`
      * `ThreadNavItem`
   * `ThreadIndex`
      * `ThreadIndexItem`
         * `MessageIndex`
            * `MessageItem`
* `/threads/:threadId`
   * `MessageIndex`
      * `MessageItem`
* `./user_profile`
   * `UserProfile`
   * `./` to indicate that should `/user_profile` be appended to the url at any point, the `UserProfile` component should display.