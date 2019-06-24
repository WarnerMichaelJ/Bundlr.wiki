```
{
  entities: {
    blogs: {
      1: {
        id: 1,
          authorId: 1,
            name: Wonderboy’s Blog,
              Description: “Dallas Mavericks Star’s Blog”,
      },
      2: {
        id: 2,
          authorId: 2,
            name: Jaren Jackson Jr.’s Amazing Blog,
              description: “Repping Memphis Grizzlies all day everyday”,
      },
      users: {
        1: {
          id: 1,
            username: “Luka_Doncic”,
        },
        2: {
          id: 2,
            username: “JJJ”,
        }
      },
      likes: {
        10: {
          id: 1,
          userId: 1,
            postId: 1,
      },
        11: {
          id: 2,
          userId: 2,
            postId: 1,
      },
        12: {
          userId: 1,
            postId: 2,
      },
        follows: {
          1: {
            id: 1,
            userId: 1,
            blogId: 1,
          },
          2: {
            id: 2,
            userId: 2,
            blogId: 1,
          },
        posts: {
          1: {
            id: 1,
            title: "Playing for Dallas after Real Madrid",
            body: "Basketball is my favorite sport, no matter the country",
            authorId: 1,
            blogId: 1
      },
          2: {
            id: 1,
            title: "Welcome to Memphis Ja!",
            body: "Can't wait to run pick and roll with you brotha",
            authorId: 2,
            blogId: 2
      },
      }

        }
      },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Title of post must be filled out"],
  },
  session: { currentUserId: 77 }
    }
```