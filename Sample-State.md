# Sample State

```js
{
    entities: {
        users: {
            0: {
                id: 0,
                username: "Anthill499"
            },
            1: {
                id: 1,
                username: "Chairman_Mechenko"
            }
        },
        photos: {
            10: {
                id: 10,
                title: "One Year Anniversary",
                description: "A beautiful day indoors coding with coffee and sushi",
                userId: 0,
                URL: using AWS so maybe some reference to that here
            },
            11: {
                id: 11,
                title: "Chugger of Milk",
                description: "One chip aftermath. RIP",
                userId: 1,
                URL: using AWS so maybe some reference to that here
            }
        },
        follows: {
            30: {
                id: 31,
                user: 0,
                followerId: 1
            },
            31: {
                id: 31,
                user: 1,
                followerId: 0
            }
        },
        comments: {
              40:{
                  id: 41,
                  photoId: 10,
                  parentId: null,
                  userId: 1,
                  content: 'This is awesome!'
                },
              41: {
                id: 41,
                photoId: 10,
                parentId: 40,
                userId: 0,
                content: 'This is ok!'
              }
        }
    },
    session: {
        id: 50,
    },
    errors: {
        signIn: ["Invalid credentials],
        signUp: ["Username must be unique", "Invalid password", "Invalid username"]
    }
    UI: {
        dark_mode: true/false (local storage?)
    },
}
```