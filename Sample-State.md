# Sample State

```js
{
    entities: {
        users: {
            [uuid]: {
                id: [uuid],
                username: "Anthill499"
            },
            [uuid]: {
                id: [uuid],
                username: "Chairman_Mechenko"
            }
        },
        photos: {
            [uuid]: {
                id: [uuid],
                title: "One Year Anniversary",
                description: "A beautiful day indoors coding with coffee and sushi",
                userId: [uuid],
            },
            [uuid]: {
                id: [uuid],
                title: "Chugger of Milk",
                description: "One chip aftermath. RIP",
                userId: [uuid],
            }
        },
        follows: {
            [uuid]: {
                id: [uuid],
                followedId: [uuid],
                followerId: [uuid]
            },
            [uuid]: {
                id: [uuid],
                followedId: [uuid],
                followerId: [uuid]
            }
        },
        comments: {
              [uuid]:{
                  id: [uuid],
                  photo_id: [uuid],
                  parent_id: [uuid],
                  user_id: [uuid],
                  content: 'This is awesome!'
                },
              [uuid]: {
                id: [uuid],
                photo_id: [uuid],
                parent_id: [uuid],
                user_id: [uuid],
                content: 'This is ok!'
              }
        }
    },
    session: {
        id: [uuid],
    },
    ui: {
        dark_mode: true/false (local storage?)
    },
}
```