```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "dogsareawesome",
                email: "dogsareawesome@gmail.com",
                name: "Richard Leung",
                age:  "18"
                about: "I love all dogs",
            },
            2: {
                id: 2,
                username: "climballday",
                email: "climballday@gmail.com",
                name: "Anthony Huang",
                age: "45"
                about: "my fingers hurt",
            },
        },
        pins: {
            1: {
                id: 1,
                userId: 1,
                description: "I love sun bathing.",
                imgURL: "www.source.com"     
            },
            2: {
                id: 2,
                userId: 2,
                description: "Finally got this route!",
                imgURL: "www.source.com",
            },
        boards: {
            1: {
                id: 1,
                userId: 1,
                name: "Dog Collection",
                description: "all these dogs are cool",
            },
            2: {
                id: 2,
                userId: 2,
                name: "Climbing Collection",
                description: "my favorite routes",
            }
        }
        pins_boards: {
            1: {
                id: 1,
                pin_id: 1,
                board_id: 1,
            },
            2: {
                id: 2,
                pin_id: 2,
                board_id: 2,
            },
        }
        saves: {
            1: {
                id: 1,
                pin_id: 1,
                user_id: 2,
            },
            2: {
                id: 2,
                pin_id: 2,
                user_id: 1,
            },
        }
        follows: {
            1: {
                id: 1,
                follower_id: 1,
                followed_id: 2,
            },
            2: {
                id: 2,
                follower_id: 2,
                followed_id: 1,
            },
        }
    },
    ui: {
        loading: true/false,
        modal: true/false,
    },
    errors: {
        login: ["Invalid username/password combination"],
        profileForm: ["This spot can't be blank"]
    },
    session: { currentUser: 1}
}
```