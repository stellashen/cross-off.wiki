```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "big_cat",
        email: "user1@gmail.com",
        img_url: "https://pixabay.com/photo-3040797/"
      },
      2: {
        id: 2,
        username: "kitty",
        email: "user2@gmail.com",
        img_url: "https://pixabay.com/photo-2641211/"
      }
    }
    lists: {
      1: {
        id: 1,
        name: "Homework",
        user_id: 1,
        tags_ids: [1],
        card_ids: [1, 2]
      }
    },
    tasks: {
      1: {
        id: 1,
        title: "Finish proposal",
        completed: false,
        description: null,
        due_date: null,
        priority: null,
        contain_checklist: false,
        user_id: 1,
        list_id: 1,
         },
      2: {
        id: 2,
        title: "Review a06",
        completed: false,
        description: null,
        due_date: null,
        priority: null,
        contain_checklist: false,
        user_id: 1,
        list_id: 1,
         }
    },
    tags: {
      1: {
        id: 1,
        tag: "app"
      }
    },
  },
  ui: {
    loading: true/false
  },
  session: {
    currentUser: {
      id: 1,
      email: "user1@gmail.com",
      img_url: "https://pixabay.com/en/lion-predator-dangerous-mane-cat-3040797/"
    }
  },
  errors: {
    session: ["Incorrect username/password"],
    listForm: ["List name cannot be blank"],
  }
}

```