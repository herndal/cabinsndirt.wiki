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
                amenities: [
                    2: null, 
                    4: "$200 if you activate it!", 
                    9: "shoot yer own elk!"
                ]
                reservations: [3]
                reviews: [4]
            }
        }
        photos: {
            8: {
                id: 8
                url: bigalaska.net/tundra_stock
                locationId: 3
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

Notes:
Location accesses amenities on locations join table to retrieve linked amenities as
well as notes, returning one object per amenity i.e. {foreign key: note}.

Bonus changes:
  For MVP Bonus: Hosting: 
    locations: []         will be added to User.
    bookings: []          will be added to User.
    hostId: int           will be added to Location.
    confirmed: boolean    will be added to Reservation.

```