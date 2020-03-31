```javascript
{
    entities: {
      users: {
         1: {
             id: 1,
             username: thegoat,
             email: thegoat23@gmail.com,
             first_name: Michael,
             last_name: Jordan
            }
         2: {
             id: 2,
             username: ballislyfe,
             email: ballislyfe92@gmail.com,
             first_name: Haejun,
             last_name: Chung
         }
         3: {
             id: 3,
             username: earthisflat,
             email: phantomdribble@gmail.com
             first_name: Kyrie,
             last_name: Irving
         }
        }
      arenas: {
          1: {
              id: 12,
              address: "333 East Trade Street",
              city: Charlotte,
              owner_id: 1,
              price: 3000
          }
          2: {
              id: 13,
              address: "291 Murray Ave",
              city: Englewood,
              owner_id: 2,
              price: 10
          }
          3: {
              id: 14,
              address: "111 Northvale St"
              city: Englewood Cliffs,
              owner_id: 3,
              price: 500
          }
      }
      bookings: {
          1: {
              id: 1, 
              hooper_id: 2,
              arena_id: 1,
              date: "2020-04-01",
              start_time: 16:00,
              end_time: 20:00
          }
          2: {
              id: 2,
              hooper_id: 3,
              arena_id: 2,
              date: "2021-02-21",
              start_time: 09:00,
              end_time: 11:00
          }
      }
      reviews: {
          1: {
              id: 1,
              author_id: 3,
              arena_id: 1,
              rating: 5,
              review: "Would book again."
          }
      }
    },
    ui: { loading: true/false },
    session: { currentUserId: 2 },
    errors: {
        login: ["Incorrect username/password"],
        signup: ["Password must be longer than 6 characters"],
        review: ["Review cannot be blank"],
        booking: ["this date is not available", "end time cannot be before start time"]
    },
}
```