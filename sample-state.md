# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Garbo Cheng",
        email: "garbocheng@gmail.com",
        userCatchphrase: "If you like to get the basketball when you're open, I'm your guy!",
        userDescription: "I am an ABCD looking to have fun playing basketball."
      },
      2: {
        id: 2,
        name: "Lebron James",
        email: "lebronjames@gmail.com",
        userCatchphrase: "Have you ever wondered what's it like to play basketball with a king?",
        userDescription: "Ended Cleveland's 52 years championship drought. Ending Lakers 5 years playoff drought."
      },
      3: {
        id: 3,
        name: "Roger Federer",
        email: "rogerfederer@yahoo.com",
        userCatchphrase: "Tick Tock Tick Tock, time is running and so is your chance to play with a legend.",
        userDescription: "When you think of tennis, you think of me."
      },
      4: {
        id: 4,
        name: "Serena Williams",
        email: "serenawilliams@hotmail.com",
        userCatchphrase: "You like watching me play on TV? Would you like to play against me?",
        userDescription: "The queen of tennis."
      }
    },
    events: {
      1: {
        id: 1,
        userId: 1,
        cityId: 2,
        categoryId: 1,
        dateTime: 2018-11-11 13:23:44,
        address: "401 Berry St",
        country: "USA",
        description: "Looking to play basketball. All skills levels welcomed.",
        numOfMembers: 10
      },
      2: {
        id: 2,
        userId: 2,
        cityId: 1,
        categoryId: 1,
        dateTime: 2018-13-11 13:23:44,
        address: "1111 S Figueroa St",
        country: "USA",
        description: "In search of smart and hardworking players to join my team.",
        numOfMembers: 10
      },
      3: {
        id: 3,
        userId: 3,
        cityId: 4,
        categoryId: 2,
        dateTime: 2018-18-11 13:23:44,
        address: "Church Rd,",
        country: "United Kingdom",
        description: "Looking for someone who can beat me.",
        numOfMembers: 10
      }
    },
    categories : {
      1: {
        id: 1,
        name: "basketball"
      },
      2: {
        id: 2,
        name: "tennis"
      },
      3: {
        id: 3,
        name: "volleyball"
      },
      4: {
        id: 4,
        name: "badminton"
      },
      5: {
        id: 5,
        name: "soccer"
      }
    },
    cities: {
      1: {
        id: 1,
        name: 'Los Angeles'
      },
      2: {
        id : 2,
        name: 'San Francisco'
      },
      3: {
        id: 3,
        name: 'Oakland'
      },
      4: {
        id: 4,
        name: 'London'
      },
      5: {
        id: 5,
        name: 'Madrid'
      }
    }
  },
  ui: {
    loading: true/false,
  },
  errors: {
    session: ["Incorrect username/password combination"],
    signUp: ["Name cannot be blank"],
    eventForm: ["Description cannot be blank", "Address cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
