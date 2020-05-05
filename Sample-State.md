```
{
 entities: {
  users: {
    1: {
      id: 1,
      username: "GordonRamsay66",
      email: "g.ramsay@yimyum.com",
      name: "Gordon Ramsay",
      bio: "My grandad cooks better than you",
      videoIds:[1,4,9],
      likedVideoIds: [1,2],
      likedCommentids: [1,2,3]
    },
    2: {
      id: 2,
      username: "GuyFieri68",
      email:"guy.fieri@yimyum.com",
      name: "Guy Fieri",
      bio: "Mayor of Flavortown",
      videoIds:[2,5,6],
      likedVideoIds: [2,4,9],
      likedCommentids: [1,2,3]

    }
  },
  videos: {
    1: {
      caption: "Perfect Way To Sear A Steak",
      creatorId: 1,
      commentIds: [1, 2, 3,...],
      likes: 10
    },
    2: {
      caption: "Top 5 Diners in Flavor Town!",
      creatorId: 2,
      commentIds: [4, 5, 6,...],
      likes: 20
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