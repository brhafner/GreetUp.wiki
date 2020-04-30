```javascript

{
    entities: {

        users: {
            11: {
                    id: 11,
                    firstName: "Jason",
                    last_name: "Statum",
                    email: "jason@aa.io",
                    phone_number: "555-555-5555"
                    home_city_id: 34,
                    meetings_joined: [1, 3],
                },
            25: {
                    id: 25,
                    firstName: "Jessica",
                    last_name: "Biele",
                    email: "jessica@aa.io",
                    phone_number: "555-555-5555"
                    home_city_id: 52,
                    meetings_joined: [5, 59],
                }
        },
        groups: {
            3: {
                id: 3,
                    organizer_id:
                    title: "Dog owners of SF"
                    about: "A place to meet other great dog, and maybe some decent owners too"
                    photo_url: "#"
                    city: 'San Francisco',
                    events: [2,303,20,84,27,2229],
                    groupees: [74,92,227,282]
            },
            19: {
                id: 19,
                    organizer_id:
                    title: "Coping with Covid!, "
                    about: "A place to discuss topis related to coping with the life in a time of coronavirus"
                    photo_url: "#"
                    city: 'San Francisco',
                    events: [2,303,20,84,27,2229],
                    groupees: [292,82,81,10,27]
            },
        events: {
            68: {
                id: 68,
                    group_id: 19,
                    organizer_id: 12,
                    start_time: 13: 30,
                    duration: 60,
                    max_capacity: 15,
                    digital: true,
                    address: null,
                    title: "",
                    details: "Let's hop on zoom and chat about how we balance family and work under the same roof",
                    city: null,
                    notes: "We will be meeting on zoom due to Covid19",
                    attendees: [4, 19, 22, 10, 73, 119]
            },
            111: {
                id: 111,
                    group_id: 3,
                    organizer_id: 57,
                    start_time: 17: 00,
                    duration: 120,
                    max_capacity: 10,
                    digital: false,
                    address: "123 Meetup Way",
                    title: "Dog walkers Unite!",
                    details: "We will meet at Crissy field to let out dogs play, while we socially distance!",
                    city: 'San Francisco',
                    notes: "Owners must remain at least 6ft apart or they will be leashed",
                    attendees: [49, 83, 33, 30, 75, 9, 73]
            },
        },
        cities: {
            10: {
                name: "San Francisco",
                    timezone: "PST",
                },
            11: {
                name: "San Diego",
                    timezone: "PST",
                },
            12: {
                name: "New York",
                    timezone: "EST",
            },
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
            chirpForm: ["Chirp body cannot be blank"],
        },
    session: { currentUserId: 25 }
}

```