```js
{
  entities: {
    photos: {
      1: {
        id: 1,
        img_url: 'sad_machine.jpg',
        title: 'sad machine',
        description: 'she depends on you',
        owner_id: 1
      },
      2: {
        id: 2,
        img_url: 'eon_break.jpg',
        title: 'eon_break',
        description: '【=◈︿◈=】',
        owner_id: 1
      }
    },
    users: {
      1: {
        id: 1,
        username: "porter"
        profile_img_url: 'porter.jpg',
        photos: [1],
        albums: [1]
      },
      2: {
        id: 2,
        username: "virtual_self"
        profile_img_url: 'virtual_self.jpg',
        photos: [2],
        albums: [2]
      }
    },
    comments: {
      1: {
        id: 1,
        body: "such feels!",
        user_id: 1,
        photo_id: 2
      },
      2: {
        id: 1,
        body: "wow!",
        user_id: 2,
        photo_id: 1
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
        owner_id: 1,
        photos: [1]
      },
      2: {
        id: 2,
        title: "virtual_self",
        description: "angel voices",
        owner_id: 2,
        photos: [2]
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