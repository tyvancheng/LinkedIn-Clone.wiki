```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "Will be starting my new role as a PM @ AMEX this coming August!",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "Was affected by mass layoffs @ AMZN. Open to work",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "You got this! Happy hump day",
        authorId: 11,
      },
    },
    users: {
      11: {
        id: 11,
        username: "Mike Horne",
        imgUrl: null,
      },
      25: {
        id: 25,
        username: "Sam Jones",
        imgUrl: "https://images.pexels.com/photos/2913125/pexels-photo-2913125.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1",
      },
    },
    likes: {
      1: {
        id: 1,
        userId: 2,
        postId: 1,
      },
    },
    comments: {
      1: {
        id: 1,
        userId: 2,
        postId: 1,
      },
    },
    network: {
      1: {
        id: 1,
        userId: 2,
        postId: 1,
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
  },
  session: {
    currentUserId: 25,
  },
}
```