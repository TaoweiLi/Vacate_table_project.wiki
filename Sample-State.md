```
{
 entities: {
  users: {
  　1: {
     id: 1,
     username: "Matthew Goode",
     email: "matgo@gmail.com",
     phone: 111-333-444,
     reservationIds: [2, 5, 8, 15],
     savedRestaurantIds: [6, 12]
    },
  　2: {
     id: 2,
     username: "Teresa Palmer",
     email: "tp1986@gmail.com",
     phone: 111-444-555,
     reservationIds: [7, 17]
     savedRestaurantIds: [6]
    },
  },
  restaurantsOverview: {
  　1: {
     id: 1,
     name: "Alexander's Steakhouse",
     address: "address1",
     description: "description1",
    }
  },
  additional_information:{
    1:{
     id: 1,
     neighborhood: "SOMA",
     operationHours: Daily 5:30 pm–9:00 pm,
     dining_style: "Fine Dining",
     dress_code: "Business Casual",
     parking_details: "Valet parking is currently not available.",
     payment_options: "AMEX, Discover, JCB, MasterCard, Visa",
     website: "http://www.alexanderssteakhousesf.com/",
     phone_number: 222-555-666
    }
  },
  reviews: {
  　1: {
     id: 1,
     rating: 4.5
     review: "Alexander's never disappoints! ",
     userId: 3,
     reservationId: 23,
     restaurantId: 1,
    }
  },
  reservations: {
  　1: {
     id: 1,
     date: "02/01/2022",
     time: "6:30 pm",
     partySize: "4",
     restaurantId: 1,
     userId: 1
    }
  }
 },
 ui: {
  loading: true/false,
  modal: true/false
 },
 errors: {
  login: ["Incorrect username/password combination"],
  submitForm: ["Required fields cannot be blank"]
 },
 session: { 
  currentUser: {
     id: 1,
     username: "Person One",
     email: "person1@gmail.com"
     }
  }
}