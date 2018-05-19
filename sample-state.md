```js
{
  entities: {
    lists: {
      1: {
        id: 1,
        name: "Homework",
        userId: 1,
      },
      2: {
        id: 2,
        name: "Shopping",
        userId: 1,
      }
    },
    tasks: {
      todos: {
        1: {
          id: 1,
          title: "Finish proposal",
          description: null,
          dueDate: null,
          completed: false,
          trash: false,
          userId: 1,
          listId: 1,
        },
        2: {
          id: 2,
          title: "Review a06",
          description: null,
          dueDate: "2018-04-03T00:00:00.000Z"
          completed: false,
          trash: false,
          userId: 1,
          listId: 1,
        },
      },
      completed: {
        3: {
          id: 3,
          title: "Laundry",
          description: null,
          dueDate: null,
          completed: true,
          trash: true,
          userId: 1,
          listId: 3,
        },
        4: {
          id: 4,
          title: "haircut",
          description: null,
          dueDate: null,
          completed: false,
          trash: true,
          userId: 1,
          listId: 3,
        },
      }
    },
    tags: {
      1: {
        id: 1,
        name: "app",
      }
    },
    taggings: {
      1: {
        id: 1,
        task_id: 1,
        tag_id: 1,
      }
    }
  },
  ui: {
    loading: false,
    modal: 'listForm',
    listId: 1,
    taskId: 2,
  },
  session: {
    currentUser: {
      id: 1,
      username: "big_cat",
      email: "user1@gmail.com",
      imgUrl: "https://pixabay.com/en/lion-predator-dangerous-mane-cat-3040797/"
    }
  },
  errors: {
    session: ["Incorrect username/password"],
    lists: ["List name cannot be blank"],
    tasks: [],
  }
}

```
