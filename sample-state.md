## Sample State

```
{
  entities: {
    users: {
      1:{
        id: 1,
        email: sample@email.com,
        full_name: "Sample State",
        username: "sampleUser",
        post_ids: [1,2,3,4],
        comment_ids: [1,2,3,4],
        liked_posts: [7,23,67],
        liked_comments: [9,10,45],
        profile_bio: "I'm a member of the website"
        followers: [1,2,3,4],
        following: [1,2,3,4]
      }
    }
    posts: {
      1: {
        id: 1,
        author_id: 2,
        caption: "I'm the caption for a post",
        liking_users: [1,2,3,4],
        comment_ids: [1,2,3,4],
        image_ids: [1,2,3,4,5,6,7,8,9,10]
      }
    }
    images: {
      1: {
        id: 1,
        post_id: 1,
        image_url: "sample_image.com",
        liking_users: [1,2,3,4]
      }
    }
    comments: {
      1: {
        id: 1,
        author_id: 124,
        body: "i'm a comment",
        post_id: 1,
        liking_users: [1,2,3,4]
      }
    }
  }
}
```