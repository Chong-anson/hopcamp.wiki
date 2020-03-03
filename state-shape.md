``` js
{
    entities:{
        users:{
            1:{
                id: 1
                username: "amazing 101",
                email: "amazing101@gmail.com"
            },
            2:{
                id: 2
                username: "blueMelon399",
                email: "lemontree@gmail.com"
            }
        },
        bookings:{
            1:{
                id: 1,
                userId: 1,
                campsiteId: 3,
                startDate: "05-20-2020",
                endDate: "05-30-2020",
                groupSize: 4
            },
            2:{
                id: 1
                userId: 2
                campsiteId: 3
                startDate: "01-17-2020",
                endDate: "01-20-2020",
                groupSize: 5
            }
        },
        campsites:{
            1:{
                id: 1,
                capacity: 20,
                price: 300,
                venue: "Yosemite",
                type: "GLAMPING,
                lat: -35.1233242,
                lng: 122.1546332
            },
            2:{
                id: 2,
                capacity: 10,
                price:  150,
                venue: "Houston",	
                type: "RV",
                lat: -35.1233242,
                lng: 122.1546332
            },
        },
        venues:{
            1:{
                id: 1,
                name: "San Francisco",
                campsites: [1, 5, 7, 10]
            }
        },
        reviews:{
            1:{
                id: 1,
                title: "best campsite","
                body: "the best experience I have ever had!",
                rating: 5
            },
            2:{
                id: 2,
                title: "poor experience",
                body: "no amentities at all!",
                rating: 2
            }
        },
        campsiteReviews:{
            1:{
                id: 1,
                reviewId: 1,
                userId: 2,
                campsiteId: 1
            }
            2:{
                id: 2,
                reviewId: 2,
                userId: 2,
                campsiteId: 2
            }
        },
        campsiteTaggings:{
            1:{
                id: 1,
                campsiteId: 3,
                tagId: 3
            },
            2:{
                id: 2,
                campsiteId: 2,
                tagId: 1
            }
        },
        activitiesTag:{
            1:{
                id: 1,
                tagName: "stargazing" 
            },
            2:{
                id:2,
                tagName: "paddling"
            }

        }
    },
    ui:{
        loading: true/false
    },
    errors:{

    },
    session:{
        currentUserId: 10
    }

}
```
