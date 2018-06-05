## Audify Sample State
```javascript
{
    entities: {
        songs: {
            1: {
                id: 1,
                name: "Song Name",
                album_id: 2,
                artist_id= album.artist_id
                song_url: "path"
            },
            2: {
                id: 2,
                name: "Song Name",
                album_id: 2,
                artist_id= album.artist_id
                song_url: "path"
            }
        },

        playlists: {
            1: {
                id: 1,
                name: "Playlist 1",
                creator_id: 1,
            }
        },

        playlist_songs: {
            1: {
                id: 1,
                playlist_id: 1,
                song_id: 1
            },
            2: {
                id: 2,
                playlist_id: 1,
                song_id: 2
            }
        },

        playlist_followers: {
            1: {
                id: 1,
                playlist_id: 1,
                user_id: 3
            },
            2: {
                id: 2,
                playlist_id: 1,
                user_id: 5
            }
        },


        errors: {
            login: ["Incorrect username/password combination"]
        },

        session: {
            current_user: {
                id: 7,
                username: AlphaUser,
                img_url: "path",
                followed_playlists_ids= [1,2,3]
            }
        },

        now_playing: {
            id: 1 //song_id,
            name: "Song Title",
            duration= 400, //calculated?
            artist_id: 2,
            img_url: "path", //album_art
            status= [paused, playing]
        }
    }
}
```