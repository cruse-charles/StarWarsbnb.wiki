`````js
{
    entities: {
        users:{
            1: {
                id: 1,
                username: "person1",
                email: "person@aa.com",
                passwordDigest: xxxxxxxx,
                sessionToken: xxxxxxxx
            }
        },
        listings:{
            1: {
                id: 1,
                title: "house1",
                address: "xxxxxxx",
                description: "xxxxx"
            }
        },
        reservations: {
            1: {
                id: 1,
                listingId: 1,
                userId: 1,
                startDate: XX/XX/XXXX,
                endDate: XX/XX/XXX
            }
        },
        reviews: {
            1: {
                id: 1,
                listingId: 1,
                userId: 1,
                cleanliness: 5,
                checkIn: 5,
                accuracy: 5,
                location: 5,
                value: 5,
                body: "text"
            }
        }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect credentials"],
        reviewForm: ["Review cannot be blank"]
    },
    session: { currentUserId: XX }
}

```