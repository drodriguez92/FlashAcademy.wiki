# Sample State
`{`
  `entities: {`
    `decks: {`
      `1: {`
        `id: 1,`
        `title: State Capitals`
        `flashcards: {New York: "Albany", California: Sacramento, Texas: "Dallas"}`
        `authorId: 23,`
        `taggerIds: [23]`
        `tags: ["History"]`
      `},`
      `2: {`
        `id: 2,`
        `title: Skeleton`
        `flashcards: {Femur: "Thighbone", Vertebra: "Small bones forming the backbone"}`
        `authorId: 9,`
        `taggerIds: [9]`
        `tags: ["MCATS", "Biology"]`
      `},`
      `3: {`
        `id: 3,`
        `title: Systems of the Body`
        `flashcards: {Circulatory system: "Circulates blood around the body", Digestive system: "Eliminates waste from the body"`
        `authorId: 9,`
        `taggerIds: [9]`
        `tags: ["MCATS", "Biology"]`
      `}`
    `},`
    `users: {`
      `9: {`
        `id: 9,`
        `username: "med_student123",`
        `authoredDeckIds: [2, 3],`
        `taggedDeckIds: [2, 3],`
        
      `},`
      `23: {`
        `id: 23,`
        `username: "middle_schooler123",`
        `authoredDeckIds: [1],`
        `taggedDeckIds: [1],`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
    `deckForm: ["Deck flashCards cannot be empty"],`
  `},`
  `session: { currentUserId: 23 }`
`}`