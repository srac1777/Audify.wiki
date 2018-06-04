## Audify Sample State


    {
        entities: {

      users: {
         1: {
            id: 1,
            username: "current_user",
            img_url: "path"
         }
      },

      songs: {
         1 : {
            id: 1,
            name: 'Added song 1',
            artist_id: 1,
            file_path: 'path'
         },
         2 : {
            id: 2,
            name: 'Added Song 2',
            artist_id: 2,
            file_path: 'path'
         }
      }

      playlists: {
         1: {
            id: 1,
            name: "Playlist 1",
            creator_id: 1,
            img_url: "path"
      }
      },
      ui: {
         loading: true / false
      },
      errors: {
         login: ["Incorrect username/password combination"]
       },
           session: { id: 1 }
    
       }
    }