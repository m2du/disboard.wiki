```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "thepurifier@league.legends",
        username: "Lucian",
        tag: "0822",
        joinedServerIds: [1, 3]
      },
      2: {
        id: 2,
        email: "furyofthenorth@league.legends",
        username: "Sejuani",
        tag: "0419",
        joinedServerIds: [1, 2]
      },
      3: {
        id: 3,
        email: "thedemonjester@league.legends",
        username: "Shaco",
        tag: "1010",
        joinedServerIds: [1, 2, 3]
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Summoner's Rift",
        ownerId: 1,
        channelIds: [1, 4]
      },
      2: {
        id: 2,
        name: "Twisted Treeline",
        ownerId: 3,
        channelIds: [2]
      },
      3: {
        id: 3,
        name: "Howling Abyss",
        ownerId: 2,
        channelIds: [3]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        serverId: 1
      },
      2: {
        id: 2,
        name: "general",
        serverId: 2
      },
      3: {
        id: 3,
        name: "general",
        serverId: 3
      },
      4: {
        id: 4,
        name: "jungle",
        serverId: 1
      }
    },
    memberships: {
      1: {
        serverId: 1,
        userId: 1
      },
      2: {
        serverId: 2,
        userId: 3
      },
      3: {
        serverId: 3,
        userId: 2
      }
    },
    invites: {
      1: {
        serverId: 1,
        url: "/jpgmUr",
        expired: false
      },
      2: {
        serverId: 3,
        url: "/mSBZZ9",
        expired: true
      },
    }
  }
}
```