```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "big_cat",
        email: "user1@gmail.com",
        imgUrl: "https://pixabay.com/photo-3040797/"
      },
      2: {
        id: 2,
        username: "kitty",
        email: "user2@gmail.com",
        imgUrl: "https://pixabay.com/photo-2641211/"
      }
    }
    lists: {
      1: {
        id: 1,
        name: "Homework",
        userId: 1,
      }
    },
    tasks: {
      1: {
        id: 1,
        title: "Finish proposal",
        completed: false,
        description: null,
        dueDate: null,
        priority: null,
        containChecklist: false,
        userId: 1,
        listId: 1,
         },
      2: {
        id: 2,
        title: "Review a06",
        completed: false,
        description: null,
        dueDate: null,
        priority: null,
        containChecklist: false,
        userId: 1,
        listId: 1,
         }
    },
    tags: {
      1: {
        id: 1,
        name: "app"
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
      imgUrl: "https://pixabay.com/en/lion-predator-dangerous-mane-cat-3040797/"
    }
  },
  errors: {
    session: ["Incorrect username/password"],
    listForm: ["List name cannot be blank"],
  }
}

```