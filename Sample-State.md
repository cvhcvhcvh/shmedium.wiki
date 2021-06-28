Sample State 
```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "samdoestaz@gmail.com",
        first_name: "Sam",
        last_name: "Sacco",
        created_at: "datetime"
      },
      2: {
        id: 2,
        email: "jackgoesbananas@gmail.com",
        first_name: "Jack",
        last_name: "Liu",
        created_at: "datetime"
      },
      3: {
        id: 3,
        email: "raphisralph@gmail.com",
        first_name: "Raph",
        last_name: "Talatala",
        created_at: "datetime"
      }
    },
    stories: {
      1: {
        id: 1,
        title: "test",
        body: "test",
        author_id: 1,
        created_at: "datetime"
      },
      2: {
        id: 2,
        title: "test",
        body: "test",
        author_id: 2,
        created_at: "datetime"
      },
      3: {
        id: 3,
        title: "test",
        body: "test",
        author_id: 3,
        created_at: "datetime"
      }
    },
    responses: {
      1: {
        id: 1,
        body: "test",
        author_id: 1,
        story_id: 11,
        created_at: "datetime"
      },
      2: {
        id: 2,
        body: "test",
        author_id: 2,
        story_id: 12,
        created_at: "datetime"
      }
    },
    follows: {
      1: {
        id: 31,
        follower_id: 1,
        followee_id: 2,
      },
      2: {
        id: 32,
        follower_id: 1,
        followee_id: 3,
      },
    },
    claps: {
      1: {
        id: 1,
        user_id: 1,
        story_id: 1,
      },
      2: {
        id: 2,
        user_id: 2,
        story_id: 2,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signup: ["First name cannot be blank."],
    login: ["Invalid Username and/or Password."]
  },
  session: {
    currentUserId: 1
  }
}
```
