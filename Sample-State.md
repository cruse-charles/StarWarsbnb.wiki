`````js
{
    entities: {
        users:{
            1: {
                id: 1,
                username: "person1",
                email: "person@aa.com",
                password_digest: xxxxxxxx,
                session_token: xxxxxxxx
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
                listing_id: 1,
                user_id: 1,
                start_date: XX/XX/XXXX,
                end_date: XX/XX/XXX
            }
        },
        reviews: {
            1: {
                id: 1,
                listing_id: 1,
                user_id: 1,
                cleanliness: 5,
                check-in: 5,
                accuracy: 5,
                location: 5,
                value: 5,
                body: "text"
            }
        },
        }
    }
```