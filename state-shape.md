``` js
{
    entities:{
        users:{
            1:{
                id: 1,
                firstName: "anthony",
                lastName: "davis",
                email: "amazing101@gmail.com",
                bookings: [2, 5, 6]
            },
            2:{
                id: 2,
                firstName: "david",
                lastName: "ronald",
                email: "lemontree@gmail.com",
                bookings: [1, 3, 4]
            }
        },
        owners:{
            1: {
                id: 1,
                userId: 3,
                campsites: [5, 6, 7]
            }
        },
        bookings:{
            1:{
                id: 1,
                userId: 1,
                campsiteId: 3,
                startDate: "05-20-2020",
                endDate: "05-30-2020",
                groupSize: 4,
            },
            2:{
                id: 1
                userId: 2
                campsiteId: 3
                startDate: "01-17-2020",
                endDate: "01-20-2020",
                groupSize: 5,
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
                lng: 122.1546332,
                description: "a good camping site in sf",
                tags: [10, 15, 17],
                photos: [14, 38],
                reviews: [3, 6],
                bookings: [10, 20]
            },
            2:{
                id: 2,
                capacity: 10,
                price:  150,
                venue: "Houston",	
                type: "RV",
                lat: -35.1233242,
                lng: 122.1546332,
                description: "a good camping site in yosemite",
                tags: [3, 5, 9],
                photos: [14, 38],
                reviews: [3, 6],
                bookings: [10, 20]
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
                rating: 5,
                userId: 2,
                campsiteId: 1
            },
            2:{
                id: 2,
                title: "poor experience",
                body: "no amentities at all!",
                rating: 2,
                userId: 2,
                campsiteId: 2
            }
        },
        tags:{
            1: {
                id: 1,
                name: "Hiking",
                categoryId: 3,
                campsites: [4, 10, 11]
            },
            2: {
                id: 2,
                name: "Hiking",
                categoryId: 3,
                campsites: [5, 15, 17]
            }
        },
        categories:{
            1: {
                id: 1,
                name: "terrain",
                tags: [1, 5, 10]
            }
            2: {
                id: 2,
                name: "activities",
                tags: [2, 7, 9]
            }
        },
        filter:{
            bounds: {
                northEast: {lat: ,lng: },
                southWest: {lat: ,lng: }
                },
            capacity: 
        }
        photos:{
            1: {
                id: 1,
                campsiteId: 3,
                url: "./images/sample.svg",
                order: 1
            }
        }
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
