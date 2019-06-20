# Backend Routes

## HTML

* GET /StaticPagesController#root

## API Endpoints

### users

* GET /api/users 
* POST /api/users - Sign Up

### session

* POST /api/session - Login
* DELETE /api/session - Logout

### posts

* GET /api/posts - Returns feed of posts
* GET /api/posts/:id - Returns a post
* POST /api/posts - Creates a post
* PATCH /api/posts/:id - Edits a post
* DELETE /api/posts/:id - Removes a post

### likes

* GET /api/likes - Liked posts
* POST /api/posts/:post_id/likes - Likes a post
* DELETE /api/posts/:post_id/likes - Unlikes a post

### follows

* GET /api/users/:userId/followers - Returns a list of people a user is following
* POST /api/users/:userId/followers - Follows a user 
* DELETE /api/users/:userId/followers/:id - Unfollows a user

