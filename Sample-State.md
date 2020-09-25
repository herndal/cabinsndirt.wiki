```
{
    entities: {
        users: {
            1: {
                id: 1
                email: "jimmyeatsmail@internet.wow
                fname: "Jimmy"
                lname: "R. Trees"
                bio: "Lonesome hermit until I found HipCamp! Come, stay, pay!"
                zipcode: "00004"
                reservations: []
                reviews: []
            }
            2: {
                id: 2
                email: hotshot@bigcorp.bucks
                fname: "Christy"
                lname: "Tasks"
                bio: "Get me out of LA! I live for a challenge!"
                zipcode: "90013"
                reservations: [3]
                reviews: [4]
            }
        }
        locations: {
            3: {
                id: 3
                description: "Firewood maybe frozen, some tree cover, cozy! BYO propane"
                address: "10 Tundra lane, Boondocks, MN 00004"
                type: "campsite"
                longitude: 43.2523
                latitude: -120.8743
                price: 65
                capacity: 2000
                amenities: [4, 9, 2]
                reservations: [3]
                reviews: [4]
            }
        }
        amenities: {
            2: {
                id: 2
                type: "bear canisters"
            }
            4: {
                id: 4
                type: "personal locating beacon"
            }
            9: {
                id: 9
                type: "propane grill"
            }
        }
        locationAmenities {
            1: {
                id: 1
                amenityId: 2
                locationId: 3
                note: null
            }
            2: {
                id: 2
                amenityId: 4
                locationId: 3
                note: "$200 if you activate it!"
            }
            3: {
                id: 3
                amenityId: 9
                locationId: 3
                note: "shoot yer own elk!"
            }
        }
        reservations: {
            3: {
                id: 3
                visitorId: 2
                locationId: 3
                startDate: 02/01/2000
                endDate: 02/04/2000
                guests: 1
                subtotal: 260
            }
        }
        reviews: {
            4: {
                id: 4
                visitorId: 2
                locationId: 3
                visitDate: 02/01/2000
                rating: 3
                title: "Clear skies"
                body: "I could see for miles, nothing at all! Great for getting away"
            }
        }
    }
    ui: {
        loading: true/false
        modal: null
    }
    errors: {
        session: ["password must be 6 characters minimum]
        reviews: ["review must not contain profane language", "a title is required"]
    }
    session: {
        currentUserId: 2
    }
}

```

Bonus changes:
entities: user: id: locations: [] will be added during MVP Bonus: Hosting
entities: user: id: bookings: [] will be added during MVP Bonus: Hosting
entities: locations: id: hostId: int will be added during MVP Bonus: Hosting
