# Basecamp Sample State

```js

{
	entities: {
        campgrouds: {
            3: {
                id: 3,
                name: "Bridgeport Reservoir Campground",
                description: "Bridgeport Reservoir is a lake at the lower end of Bridgeport Valley in Mono County, California.",
                location: "Yosemite",
                state: "California",
                numSites: 5,
                numCabin: 1,
                numRv: 1,
                numTent: 3,
                activities: ["Biking", "Hiking", "Boating", "Fishing"],
                naturalFeat: ["Beach", "Desert", "Hot Spring", "Lake"]
            }

        },
		campsites: {
			1: {
				id: 1,
				hostId: 1,
				name: "Site 13 - Mountain Views - Right On the Water",
				price: 45,
				latitude: 38.2891,
				longitude: 119.2263,
				numSites: 31,
				maxGuests: 6,
				minNights: 1,
				cabin: false,
                rvPark: false,
                treeHouse: false,
				parking: true,
				toilets: true,
				pets: true,
				wifi: false,
				campfires: false,
				showers: true,
				potableWater: false,
				kitchen: false,
				garbage: true,
				picnicTable: true,
				checkinTime: "After 2pm",
				checkoutTime: "Before 12pm"
			}
		},
		bookings: {
			2: {
				id: 2,
				campgroundId: 2,
				userId: 3,
				bookedPrice: 28,
				numGuests: 8,
				checkinDate: 10/01/2022,
				checkoutDate: 10/05/2022
			}
		},
		reviews: {
			4: {
				id: 4,
				authorId: 10,
				campgroundId: 2,
				recommended: true,
				body: "Great place to stay. So many great activities all around. Quiet 
                                      and nicely kept.",
				createdAt: 09/15/2022
			}
		},
		users: {
			17: {
				id: 17,
				firstName: "Bob",
				lastName: "Gillman",
				email: "bobgillman@gmail.com",
				zipcode: 94118
			}
		}
	},
	ui: {
	        loading: false,
		modal: true,
		reviewSorting: ["recent", "best"]
		},
	errors: {
		signup: ["Please enter a valid email"],
		login: ["Incorrect email/password"],
		checkInDate: ["Checkin date is unavailable"]
		},
	session: { currentUserId: 31 }
}

```