## User Database Schema
![](https://github.com/dpark189/InstaPound/blob/master/wiki%20images/database_schema_users.png?raw=true)

## Post Database Schema
![](https://github.com/dpark189/InstaPound/blob/master/wiki%20images/database_schema_posts.png?raw=true)

* foreign_keys: author_id

## Image Database Schema
![](https://github.com/dpark189/InstaPound/blob/master/wiki%20images/database_schema_images.png?raw=true)

* foreign_keys: post_id
* photos should be turned into an array of url strings

## Likes Database Schema
![](https://github.com/dpark189/InstaPound/blob/master/wiki%20images/database_schema_likes.png?raw=true)

* foreign_keys: user_id, liked_item_id 
  * liked_item_id: polymorphic association, could refer to a liked post or comment.
  * Model level validations will check for unique pairings of user_id, liked_item_id, and liked_item_type.

## Follows Database Schema
![](https://github.com/dpark189/InstaPound/blob/master/wiki%20images/database_schema_follows.png?raw=true)
* foreign_keys: follower_id, followed_user_id

## Comments Database Schema 
![](https://github.com/dpark189/InstaPound/blob/master/wiki%20images/database_schema_comments.png?raw=true)
* foreign_keys: author_id, post_id