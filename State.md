```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "parkg748",
        password_digest: "fh8hffhcrqhfg4ry23hfneiuvfre",
        session_token: "fwhu9fh24hrh2fncuifnwufnwf"
      }
    },
    projects: {
      1: {
        id: 1,
        title: "Walking India: Year 6 of a Global Journalism Journey",
        category: "Journalism",
        location: "Santa Fe, NM",
        user_id: 1
      }
    },
    rewards: {
      1: {
        id: 1,
        title: "WALKING PARTNER",
        project_id: 1
      }
    },
    comments: {
      1: {
        id: 1,
        body: "A peaceful process of learning and growing into a close to crafted version of oneself.",
        user_id: 2,
        project_id: 1,
        update_id: 1
      }
    },
    updates: {
      1: {
        id: 1,
        title: "17 Days Remaining: An "Abundance" of Generosity Now Doubles Your Impact",
        body: "Dear friends, With public attention understandably riveted on the painful drama unfolding in Washington, D.C., maintaining the momentum of philanthropic efforts such as ours is always a challenge. But we can’t stop walking now, midway up our journey’s crowdfunding slope. We ask you to urge your friends and networks to join the Out of Eden Walk trek, to assist us in our mission of using thoughtful storytelling to build bridges among people a...",
        user_id: 1,
        project_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectTitle: ["Project title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```