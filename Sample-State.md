```
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "firstName": "Matthew",
        "lastName": "Goode",
        "email": "matgo@gmail.com",
        "phoneNumber": "111-333-444"
      }
    },
    "restaurants": {
      "1": {
        "id": 1,
        "name": "Alexander's Steakhouse",
        "address": "address1",
        "description": "description1",
        "cuisine": "Steakhouse, Japanese, Steak",
        "neighborhood": "SOMA",
        "operationHours": "Daily 5:30 pm–9:00 pm",
        "diningStyle": "Fine Dining",
        "dressCode": "Business Casual",
        "parkingDetails": "Valet parking is currently not available.",
        "paymentOptions": "AMEX, Discover, JCB, MasterCard, Visa",
        "website": "http://www.alexanderssteakhousesf.com/",
        "phoneNumber": "222-555-666"
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "rating": 4.5,
        "review": "Alexander's never disappoints! ",
        "userId": 1,
        "reservationId": 23,
        "restaurantId": 1
      }
    },
    "reservations": {
      "1": {
        "id": 1,
        "date": "02/01/2022",
        "time": "6:30 pm",
        "partySize": 4,
        "restaurantId": 1,
        "userId": 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  "errors": {
    "login": ["Invalid email or password"],
    "submitForm": ["Required fields cannot be blank"]
  },
  "session": {
    currentUserId: 1
  }
}