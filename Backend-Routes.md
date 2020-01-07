# HTML

* `GET /` `RootController#root` 

# API Endpoints 

## `users`

* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature 
* `POST /api/users` - sign up

## `session`

* `POST /api/session` - log in
* `DELETE /api/session` - sign out

## `forums`

* `GET /api/forums` - returns all forums
* `GET /api/forums/:forumId` - returns forum with :forumId

## `posts`

* `POST /api/forums/:forumId/posts` - create new post in forum
* `GET /api/forums/:forumId/posts` - returns all posts in forum

