# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Garbo Cheng",
        email: "garbocheng@gmail.com"
      },
      2: {
        id: 2,
        name: "Lebron James",
        email: "lebronjames@gmail.com"
      },
      3: {
        id: 3,
        name: "Roger Federer",
        email: "rogerfederer@yahoo.com"
      },
      4: {
        id: 4,
        name: "Serena Williams",
        email: "serenawilliams@hotmail.com"
      }
    },
    profile: {
      1: {
        id: 1,
        user_id: 1,
        img_url: "/imgs/profile/garbo"
        user_catchphrase: "If you like to get the basketball when you're open, I'm your guy!",
        user_description: "I am an ABCD looking to have fun playing basketball."
      },
      2: {
        id: 2,
        user_id: 2,
        img_url: "/imgs/profile/lebron"
        user_catchphrase: "Have you ever wondered what's it like to play basketball with a king?",
        user_description: "Ended Cleveland's 52 years championship drought. Ending Lakers 5 years playoff drought."
      },
      3: {
        id: 3,
        user_id: 3,
        img_url: "/imgs/profile/roger"
        user_catchphrase: "Tick Tock Tick Tock, time is running and so is your chance to play with a legend.",
        user_description: "When you think of tennis, you think of me."
      },
      4: {
        id: 4,
        user_id: 4,
        img_url: "/imgs/profile/serena"
        user_catchphrase: "You like watching me play on TV? Would you like to play against me?",
        user_description: "The queen of tennis."
      },
    },
    events: {
      1: {
        id: 1,
        user_id: 1,
        category_id: 1,
        date_time: 2018-11-11 13:23:44,
        address: "401 Berry St",
        city: "San Francisco",
        country: "USA",
        description: "Looking to play basketball. All skills levels welcomed.",
        num_of_members: 10
      },
      2: {
        id: 2,
        user_id: 2,
        category_id: 1,
        date_time: 2018-13-11 13:23:44,
        address: "1111 S Figueroa St",
        city: "Los Angeles",
        country: "USA",
        description: "In search of smart and hardworking players to join my team.",
        num_of_members: 10
      },
      3: {
        id: 3,
        user_id: 3,
        category_id: 3,
        date_time: 2018-18-11 13:23:44,
        address: "Church Rd,",
        city: "London",
        country: "United Kingdom",
        description: "Looking for someone who can beat me.",
        num_of_members: 10
      }
    },
    joined_events: {
      1: {
        id: 1,
        user_id: 1
        event_id: 1
      },
      2: {
        id: 2,
        user_id: 1
        event_id: 2
      },
      3: {
        id: 3,
        user_id: 2
        event_id: 1
      },
      4: {
        id: 4,
        user_id: 2
        event_id: 3
      },
      5: {
        id: 5,
        user_id: 3
        event_id: 3
      }
    },
    hosted_events: {
      1: {
        id: 1,
        user_id: 1
        event_id: 1
      },
      2: {
        id: 2,
        user_id: 2
        event_id: 2
      },
      3: {
        id: 3,
        user_id: 3
        event_id: 3
      },
      4: {
        id: 4,
        user_id: 4
        event_id: 4
      },
      5: {
        id: 5,
        user_id: 5
        event_id: 5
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
    event_category: {
      1: {
        id: 1,
        category_id: 1,
        event_id: 1
      },
      2: {
        id: 2,
        category_id: 1,
        event_id: 2
      },
      3: {
        id: 3,
        category_id: 2,
        event_id: 3
      },
      4: {
        id: 4,
        category_id: 2,
        event_id: 4
      }
    }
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
    login: ["Incorrect username/password combination"],
    signUpForm: ["Name cannot be blank"],
    eventForm: ["Description cannot be blank", "Address cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
