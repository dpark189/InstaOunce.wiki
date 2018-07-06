## Front End Routes

***

* `/` - Homepage
  * Not logged in: user sign up
  * Logged in: homepage with user's feed which shows posts by users they are following
  * Can comment or like on posts
* `/login` - login page
* `/explore` - post index
* `/explore/:post_id` - post show 
  * Can comment or like
  * Shows count of likes and comments
* `/:username` - user show page
  * If following the user, will see private posts
  * If not following the user, will only see public posts
* `/:username/edit` - user information edit page
* `/post/:post_id` - post show page

## API Endpoints

***

### Users 

* `GET /api/users/:id` - returns the users information including ids of liked comments/posts, users they are following, and users following them
* `POST /api/users` - create a new user
* `GET /api/users` - return all users
* `PATCH /api/users/:user_id` - update user information
* `DELETE /api/users/:user_id` - delete user
* `(custom) POST /api/users/:user_id/follows` - create follow 
* `(custom) DELETE /api/follows/:follow_id` - delete follow

### Session

* `POST /api/session` - logs in the user
* `DELETE /api/session` - logs out the user

### Posts 

* `GET /api/posts` - returns all pictures
* `GET /api/users/:user_id/pictures/:id` - returns the picture information
* `POST /api/posts` - creates a new picture
* `DELETE /api/posts/:post_id` - delete a picture
* `PATCH /api/posts/:post_id` - update picture
* `(custom) POST /api/posts/:post_id/likes` - create new like for a post

### Comments 

* `GET /api/post/:post_id/comments` - returns all comments for a post
* `POST /api/post/:post_id/comments` - comment on a post
* `POST /api/comments/:comment_id` - comment on a comment 
* `(custom) GET /api/comment/:comment_id/comments` - returns all comments for a comment
* `DELETE /api/comments/:comment_id` - delete comment
* `PATCH /api/comments/:comment_id` - edit comment
* `(custom) POST /api/comments/:comment_id/likes` - create new like for a comment

### Likes 

* `DELETE /api/likes/:like_id` - delete like