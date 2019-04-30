```javascript
{
  entities: {
    users: {
      1: { 
       id: 1,
       username: "John Smith", 
       email: "j_smith2019@gmail.com",
       bio: "My passions are sleeping and nap",
       postIds: [1, 2, 3],
       followerIds: [2, 4]     
      },
      2: {
       id: 2, 
       username: "Jane Doe",
       email: "plain_jane04@hotmail.com",
       bio: "I really enjoy short walks to my bed", 
       postIds: [4, 5],
       followerIds: [1, 5]
      }
    },
    likes: {
      11: {   
        id: 11,
        postId: 1,
        userId: 2   
      },
      25: {
        id: 25,
        postId: 2, 
        userId: 1
      }
    },
    comments: {
      10: {
        id: 10, 
        userId: 2,
        postId: 1,
        content: "nap time is the best."
      },
      12: {
        id: 12,
        userId: 1,
        postId: 2,
        content: "I like to nap on a hammock." 
      }
    }
    follows: {
      10: {
        id: 10,
        userId: 1, 
        followerId: 2
      },
      11: {
        id: 11,
        userId: 1, 
        followerId: 3
      },
      12: {
        id: 12,
        userId: 2, 
        followerId: 1
      }
    }
    posts: {
      10: {
        id: 10,
        userId: 1, 
        location: "HammockVille, CA"
        caption: "Hammocks are the best"
        commentIds: [2, 3]
        likesId: [11]
      },
      11: {
        id: 11, 
        userId: 2, 
        location: "San Francisco, CA"
        caption: "I need a nap"
        commentIds: [5, 7]
        likesId: [12, 14]
      }
    }
  },
  ui: {
    loading: true
  },
  errors: {
    session: ["Invalid Credentials"],
    postForm: ["Caption body cannot be blank"],
  },
  session: { currentUserId: 3 }
}
```