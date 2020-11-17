```javascript
{
  entities: {
    users: {
        1: {
          id: 1,
          email: "test1@gmail.com",
          movieIds: [1]
       },
        2: {
          id: 2,
          email: "test2@yahoo.com",
          movieIds: [2]
       }
    },

    movies: {
         1: {
          id: 1
          title: "The Hobbit: An Unexpected Journey",
          year: "2012",
          genreIds: [1,2]
         },
         2: {
          id: 2
          title: "The Hobbit: The Battle of the Five Armies",
          year: "2014",
          genreIds: [1,2]
         }
    },

   genres: {
           1: { 
            id: 1,
            name: Sci-Fi
            movieIds: {[1,2,3]}
           }
   }

  },

  errors: {
    login: ["Invalid Credentials"],
  },


   session: { currentUserId: 1 },

   ui: {loading, modal for movie trailer or short info}

}