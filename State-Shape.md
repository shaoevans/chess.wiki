```{
  entities: {
    games: {
       1: {
          id: 1,
          blackId: 1,
          whiteId: 4,
          moveString: "A2B4H1G7"
       },
       2: {
          id: 2,
          blackId: 2,
          whiteId: 3,
          moveString: "A2B4H1G7"
       },
       3: {
          id: 3,
          blackId: 5,
          whiteId: 6,
          moveString: "A2B4H1G7"
       },
    },
    users: {
      1: {
         id: 1,
         userName: "chess_god123"
         games: [1]
      },
      2: {
         id: 2,
         userName: "chess_noob3"
         games: [2]
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postFormTitle: ["Post body cannot be blank"],
    postFormTitle: ["Post title cannot be blank"]
  },
  session: { currentUserId: 25 }
}```