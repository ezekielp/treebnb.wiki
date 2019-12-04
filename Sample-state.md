```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "PeterPan1904",
                email: "pete@neverland.com",
                treehouseIds: [6, 7]
            },
            2: {
                id: 2,
                username: "TheRealJohnCReilly",
                email: "johnc@stepbrothersmovie.com",
                bookingIds: [13, 15],
                reviewIds: [9]
            },
            3: {
                id: 3,
                username: "KevinM",
                email: "kev@homealone.com",
                treehouseIds: [8],
                bookingIds: [14],
                reviewIds: [4]
            }
        },
        treehouses: {
            6: {
                id: 6,
                name: "Heaven Above",
                description: "The leafiest, lushest, greenest treehouse on the planet",
                address: "113 Never Never Drive",
                ownerId: 1
            },
            7: {
                id: 7,
                name: "Peter's Playhouse",
                description: "Views of the lagoon with flamingos flying over it",
                address: "95 Island Road",
                ownerId: 1
            },
            8: {
                id: 8,
                name: "A Very Solid Treehouse",
                description: "All the amenities you expect from an eight-year-old's backyard treehouse",
                address: "671 Lincoln Ave",
                ownerId: 3,
                imgUrl: "https://cdn.editorchoice.com/wp-content/uploads/2019/11/treehouse.jpg"
            }
        },
        bookings: {
            13: {
                id: 13,
                treehouseId: 6,
                guestId: 2,
                start_date: "2020/01/01",
                end_date: "2020/01/08"
            },
            14: {
                id: 14,
                treehouseId: 8,
                guestId: 2,
                start_date: "2020/05/15",
                end_date: "2020/05/18"
            },
            15: {
                id: 15,
                treehouseId: 7,
                guestId: 3,
                start_date: "2020/03/22",
                end_date: "2020/03/27"
            }
        },
        reviews: {
            4: {
                id: 4,
                title: "Not exactly 'Heavenly'",
                body: "This treehouse lacked the lush greenery promised. Granted, it was fall, and the leaves were a beautiful shade of cider-orange instead. But still. Planning to go back anyway.",
                treehouseId: 6,
                reviwerId: 2
            },
            9: {
                id: 9,
                title: "Best Treehouse EVER",
                body: "If you're looking for a tropical paradise, this is the place for you",
                treehouseId: 7,
                reviwerId: 3
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        bookingForm: ["Must select a valid start and end date"],
        reviewForm: ["Review body cannot be blank"],
        treehouseForm: ["Address cannot be blank"]
    },
    session: {
        currentUserId: 3
    }
}
```