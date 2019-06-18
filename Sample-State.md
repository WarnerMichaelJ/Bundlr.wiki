{
  entities: {
    blogs: {
      1: {
        id: 1,
          author_id: 1,
            name: Wonderboy’s Blog,
              Description: “Dallas Mavericks Star’s Blog”,

      },
      2: {
        id: 2,
          author_id: 2,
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
          user_id: 1,
            post_id: 1,
      },
        11: {
          id: 2,
          user_id: 2,
            post_id: 1,
      },
        12: {
          user_id: 1,
            post_id: 2,
      },
        follows: {
          1: {
            id: 1,
            user_id: 1,
            blog_id: 1,
          },
          2: {
            id: 2,
            user_id: 2,
            blog_id: 1,
          },
        posts: {
          1: {
            id: 1,
            title: "Playing for Dallas after Real Madrid",
            body: "Basketball is my favorite sport, no matter the country",
            author_id: 1,
            blog_id: 1
      },
          2: {
            id: 1,
            title: "Welcome to Memphis Ja!",
            body: "Can't wait to run pick and roll with you brotha",
            author_id: 2,
            blog_id: 2
      },
      }

        }
      }
    }
  }
}
