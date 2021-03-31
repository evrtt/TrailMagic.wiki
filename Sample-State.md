```javascript

{
  entities: {
    locale: {
      2: {
        id: 2,
        localName: "Colorado",
      }
    },
    trail: {
      4: {
        id: 4,
        title: "Quandary Peak Trail",
        lat: 39.44002,
        long: -105.37482,
        difficulty: "Hard",
        length: 6.2,
        description: "One of Colorado's easiest, most accessible and most popular 14'rs, Quandary Peak is a steep 6 mile out and back trail just 20 minutes south of Breckenridge.",
        estimatedTime: 5.0,
        trailSaveIds: [19, 12, 8, 10],
        waypointIds: [4, 12],
        reviewIds: [6, 15] 
      },
      trailSaves: {
        19: {
          id: 19,
          userId: 2096,
          trailId: 2,
          completed: true
        },
        12: {
          id: 12,
          userId: 2096,
          trailId: 5,
          completed: false
        },
        8: {
          id: 8,
          userId: 2096,
          trailId: 3,
          completed: true
        },
        10: {
          id: 10,
          userId: 2096,
          trailId: 1,
          completed: true
        }
    },
      waypoints: {
        4: {
          id: 4,
          lat: 39.44010,
          long: -105.37498,
          trail_id: 4,
          body: "Saw five mountain goats",
          commentIds: []
        }
        12: {
          id: 12,
          lat: 39.44016,
          long: -105.37502,
          trail_id: 4,
          body: "False summit",
          commentIds: []
        }
      },
      reviews: {
        6: {
          id: 6,
          body: "I love this hike this was my 12th time up Quandary. Extremely crouded but still a fantastic hike. I recommend getting there as early as possible to find parking.",
          rating: 4,
          authorID: 1345,
          trailId: 4,
          commentIds: [34, 11]
        },
        15: {
          id: 15,
          body: "Way too many people - took me an hour to park. I am never doing this hike again.",
          rating: 1,
          authorID: 980,
          trailId: 4,
          commentIds: []
        },
      },
      comments: {
        34: {
          body: "Thanks for the parking recomendation. Got here at 5:00 AM and was able to park. On our way out saw people walking up the road from their cars a mile from the trailhead.",
          authorId: 3456,
          reviewId: 6,
          waypointId: null,
        },
        11: {
          body: "12 times is too many. You should branch out.",
          authorId: 834,
          reviewId: 6,
          waypointId: null,
        }
      }
    }
  },
  ui: {
    loginModal: false
  },
  errors: {
    login: ["trailname cannot be blank"],
    commentForm: ["Must be logged in to leave comment"]
  }, 
  session: { currentUserId: 2096 }
}

```