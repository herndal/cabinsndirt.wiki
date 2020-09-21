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
                locations: [3]
                reservations: []
                bookings: [6]
                balance: 260.00
            }
            2: {
                id: 2
                email: hotshot@bigcorp.bucks
                fname: "Christy"
                lname: "Tasks"
                bio: "Get me out of LA! I live for a challenge!"
                zipcode: "90013"
                locations: []
                reservations: [3]
                bookings: []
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
                host_id: 1
                amenities: [4, 9, 2]
                reservations: [3]
                reviews: [4]
            }
        }
        amenities: {
            2: {
                id: 2
                type: "bear canisters"
                note: "enough for an army"
                location_id: 3
            }
            4: {
                id: 4
                type: "personal locating beacon"
                note: "$200 if you activate it!"
                location_id: 3
            }
            9: {
                id: 9
                type: "propane grill"
                note: "shoot yer own elk!"
                location_id: 3
            }
        }
        reservations: {
            3: {
                id: 3
                visitor_id: 2
                location_id: 3
                start_date: 02/01/2000
                end_date: 02/04/2000
                guests: 1
                subtotal: 260
            }
        }
        reviews: {
            4: {
                id: 4
                visitor_id: 2
                location_id: 3
                visit_date: 02/01/2000
                rating: 3
                title: "Clear skies"
                body: "I could see for miles, nothing at all! Great for getting away"
            }
        }
    }
    ui: {
        loading: true/false
    }
    errors: {
        session: ["password must be 6 characters minimum]
        reviews: ["review must not contain profane language", "a title is required"]
    }
    session: {
        currentUserId: null
    }
}










```