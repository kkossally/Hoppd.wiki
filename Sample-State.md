[Home](https://github.com/kkossally/Hoppd/wiki/Home)

``` js
{
  entities: {
      users: {
        1: {
          id: 1,
          username: 'gwen_brooks',
          imageURL: null,
          checkinIds: [1,2,6]
        },
        7: {
          id: 7,
          username: 'dante_alighieri',
          imageURL: null,
          checkinIds: [5]
        },
        16: {
          id: 16,
          username: 'julian_barnes',
          imageURL: null,
          checkinIds: [1,4,8,9]
        }
      },
      beers: {
        100: {
          id: 100,
          name: "Delirium Tremens",
          style: "Belgian Strong Golden Ale",
          ABV: 8.5,
          IBU: 26,
          description: "It uses three different kinds of yeast to produce a unique flavor."
          breweryId: 9,
          checkinIds: [1]
        }
      },
      breweries: {
        9: {
          id: 9,
          name: "Hyughe Brewery",
          type: "Micro Brewery",
          locationId: "72",
          beerIds: [100]
        }
      },
      checkins: {
        1: {
          id: 1,
          body: null,
          rating: 4.75,
          imageURL: null,
          authorId: 5,
          beerId: 100
        }
      },
      locations: {
        72: {
          id: 72,
          name: "Melle Vlaanderen Belgium"
        }
      }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username and/or password"],
    beerForm: ["That beer already exists"]
  },
  session: { currentUserId: 7 }
}
```