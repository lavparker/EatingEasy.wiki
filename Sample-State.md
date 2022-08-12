```js {
    entries:{
        users: {
            1: {
                id: 1, 
                firstName: Lavender, 
                lastName: Edwards,
                username: veganwun93,
                email: junkmailsnofun@fanmail.com,
                reservations: [1], 
                reviews: [2], 
                saves: [1]
            },
            2: {
                id: 2, 
                firstName: Valerie, 
                lastName: Winslow,
                username: tmaxwell89,
                email: justanotheremail@youwho.com, 
                reservations: [2],
                reveiws: [1],
                saves: [2]
            }
        },
        restaurants: {
            20: {
                id: 20, 
                name: "Red Rooster Harlem",
                address: "310 Lenox Ave, New York, NY 10027",
                phoneNumber: (212) 792-9001,
                cuisine: "Soul food, American",
                details: "Located in the heart of Harlem. Red Rooster Harlem celebrates the roots of American cuisine.",
                additonalFeatures: "Bar/Lounge, Entertainment,Gender Neutral Restrooms, Wheelchair Access" ,
                    hours: "Mon–Thu 12:00 pm–9:00 pm Fri 12:00 pm–9:45 pm Sat 11:00 am–9:45 pm Sun 11:00 am–9:00 pm" ,
                dressCode: "Smart Casual",
                website:"https://www.redroosterharlem.com/" ,
                diningStyle: "Casual Elegant"
                reservations: [3],
                reviews: [3]
            }
        },

        reservations: {
            8: {
                id: 8,
                userId: 2,
                restaurantId: 10, 
                firstName: Valerie,
                lastName: Winslow, 
                phoneNumber: (808) 612-5555,
                email: "justanotheremail@youwho.com",
                date: "Monday, August 8th, 2022",
                time: "8:00 p.m.", 
                partySize: 14, 
            }
        }, 

        reviews: {
            5: {
                id: 5, 
                userId: 2, 
                restaurantId: 10, 
                overallRating: 4, 
                foodRating: 5, 
                ambianceRating: 4, 
                valueRating: 4, 
                noiseLevel: 3,
                body: "Must try the salmon!!!"
            }
        }, 

        favorites: {
            1: {
                id: 1, 
                userId: 2, 
                restaurantId: 10, 
            }
        }
    }

    ui: {
        modals: SignIn/SignUp
    }, 

    errors: {
        login: ['This email/password combination does not match our records'],
        signup: ["Must input first name and last name, username and password."],
        reservations:["must include name, date, time, and party size"], 
        reviews: ["must include a comment"]
    },

    session: { currentUserId: 1 }

}```