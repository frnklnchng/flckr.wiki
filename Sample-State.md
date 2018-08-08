```js
{
  entities: {
    photos: {
      1: {
        id: 1,
        imgUrl: 'sad_machine.jpg',
        title: 'sad machine',
        description: 'she depends on you',
        ownerId: 1
      },
      2: {
        id: 2,
        imgUrl: 'eon_break.jpg',
        title: 'eon_break',
        description: '【=◈︿◈=】',
        ownerId: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "porter"
        profileImgUrl: 'porter.jpg',
        photoIds: [1],
        albumIds: [1]
      },
      2: {
        id: 2,
        username: "virtual_self"
        profileImgUrl: 'virtual_self.jpg',
        photoIds: [2],
        albumIds: [2]
      }
    },
    comments: {
      1: {
        id: 1,
        body: "such feels!",
        userId: 1,
        photoId: 2
      },
      2: {
        id: 1,
        body: "wow!",
        userId: 2,
        photoId: 1
      }
    },
    tags: {
      1: {
        id: 1,
        name: "worlds"
      },
      2: {
        id: 2,
        name: "virtual"
      }
    },
    albums {
      1: {
        id: 1,
        title: "worlds",
        description: "now please, see what I see",
        ownerId: 1,
        photoIds: [1]
      },
      2: {
        id: 2,
        title: "virtual_self",
        description: "angel voices",
        ownerId: 2,
        photoIds: [2]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Username or password incorrect, please try again!"]
  },
  session: {
    id: 2
  }
}
```