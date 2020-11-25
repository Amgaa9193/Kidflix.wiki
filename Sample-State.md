```javascript
{
  entities: {
    users: {
        1: {
          id: 1,
          email: "test1@gmail.com",
          movieIds: [1],
          mylistMovieIds: [1,2]
       },
        2: {
          id: 2,
          title: "test2@yahoo.com",
          movieIds: [2],
          mylistMovieIds: [1,2]
       }
    },

    movies: {
         1: {
          id: 1,
          title: "True and The Rainbow Kingdom",
          description: "True and her friend Bartleby the cat goes on their next adventure.",
          duration: 0.47,
          rating: TV-Y
         },
         2: {
          id: 2,
          title: "StarBeam",
          description: "StarBeam saves the day and stoppes the trouble with bubbles.",
          duration: 1.47,
          rating: PG
         }
    },

   genres: {
           1: { 
            id: 1,
            name: Sci-Fi,
            movieIds: [1,2,3]
           }
  },

  errors: {
    session: ["Invalid Credentials"],
  },


  session: { 
          currentUserId: {
          id: 17,
          email: "demoUser@yahoo.com"                       
          } 
          
  },

  ui: {
       email: {"amgaa@mail,com"},
       modals: {'info'}
      }

}