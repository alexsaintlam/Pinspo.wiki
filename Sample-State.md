```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "dogsareawesome",
                email: "dogsareawesome@gmail.com",
                firstName: "Richard",
                lastName: "Leung",
                about: "I love all dogs",
                pins: [1],
                boards: [1],
                followers: [2],
                following: [2]
            },
            2: {
                id: 2,
                username: "climballday",
                email: "climballday@gmail.com",
                firstName: "Anthony",
                lastName: "Huang",
                about: "my fingers hurt",
                pins: [2],
                boards: [2],
                followers: [1],
                following: [1]
            },
        },
        pins: {
            1: {
                id: 1,
                userId: 1,
                board_id: [1],
                description: "I love sun bathing.",
                imgURL: "www.source.com"     
            },
            2: {
                id: 2,
                userId: 2,
                boards: [2],
                description: "Finally got this route!"
                imgURL: "www.source.com",
                
            },
        boards: {
            1: {
                id: 1,
                userId: 1,
                name: "Dog Collection",
                description: "all these dogs are cool",
                pins: [1]
            },
            2: {
                id: 2,
                userId: 2,
                name: "Climbing Collection",
                description: "my favorite routes",
                pins: [2],
            }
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