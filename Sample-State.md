{

    entities: {

        users: {

            11: {

                id: 11,
                    nickname: "Jason",
                    home_city_id: "SAN",
                    meetings_joined: [1, 3],        
                    session_token: "######",
                },
            25: {
                id: 25,
                    nickname: "Jason",
                    home_city_id: 23,
                    meetings_hosted: [2, 12],
                    session_token: "######",
                }
            },
        meetings: {
            1: {
                id: 1,
                host_id: 12,
                start_time: 13:30,
                duration: 60,
                max_capacity: 15,
                digital: true,
                address: null,
                city_id: 1,
                notes: "We will be meeting on zoom due to Covid19",
                attendees: [4,19,22,10,73,119]
            },
            1: {
                id: 1,
                host_id: 57,
                start_time: 17:00,
                duration: 120,
                max_capacity: 10,
                digital: false,
                address: "123 Meetup Way",
                city_id: 1,
                notes: "Please join us on the back patio",
                attendees: [49,83,33,30,75,9,73]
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