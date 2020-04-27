```
{
 entities: {
  users: {
    1: {
      id: 1,
      username: "GordonRamsay66",
      videoIds:[1,4,9],
    },
    2: {
      id: 2,
      username: "GuyFieri68",
      videoIds: [2,5,6],
    }
  },
  videos: {
    1: {
      caption: "Perfect Way To Sear A Steak",
      creatorId: 1,
    },
    2: {
      caption: "Top 5 Diners in Flavor Town!",
      creatorId: 2,
    }
  },
  comments: {
    1: {
      body: "Welcome to Flavor Town!"
      authorId: 2,
      videoId: 1,
    },
    2: {
      body: "You've got to be joking"
      authorId: 1,
      videoId: 2,
    }
  },
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Incorrect username/password"]
  },
  session: { currentUserId: 2 }
}
}
```