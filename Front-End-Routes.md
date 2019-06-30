## __'Component Organization'__
- Root
   * App
      - NavBar
      - Main Component
         * Post Component
            - Comment Component

## __`Routes`__
* `/` when not logged in
   - Splash
* `/` when logged in
   - Feed
* `/signup`
   - Sign-up Form
* `/login`
   - Session Form
* `/:username`
   - Profile Page
   - Post Index
* `/posts/new`
   - Post Form
* `/posts/:postId`
   - Post Show
* `posts/:postId/edit`
   - Edit Post
* `/saved`
   - Saved Posts Index