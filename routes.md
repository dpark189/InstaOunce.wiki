## Front End Routes

***

* `/`
  * Not logged in: user sign up
  * Logged in: homepage with user's feed which shows posts by users they are following
  * Can comment or like on posts
* `/login`
* `/explore` post index
* `/explore/:post_id` post show 
  * Can comment or like
  * Shows count of likes and comments
* `/:username` user show page
  * If following the user, will see private posts
  * If not following the user, will only see public posts
* `/:username/edit` user information edit page
* `/post/:post_id` post show page

## API Endpoints

***

### Users 

* `GET /api/users/:id` - returns the users information including ids of liked comments/posts, users they are following, and users following them
* `POST /api/users` - create a new user
* `GET /api/users` - return all users
* `PATCH /api/users/:user_id` - update user information
* `DELETE /api/user/:user_id` - delete user
* `(custom) POST /api/user/:user_id/follows` - create follow 
* `(custom) DELETE /api/follows/:follow_id` - delete follow

### Session

* `POST /api/session` - logs in the user
* `DELETE /api/session` - logs out the user

### Posts 

* `GET /api/post` - returns all pictures
* `GET /api/users/:user_id/pictures/:id` - returns the picture information
* `POST /api/post` - creates a new picture
* `DELETE /api/post/:id` - delete a picture
* `PATCH /api/post/:id` - update picture
* 
