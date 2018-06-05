
# React Component Hierarchy with Wireframes

###  Functional Component Hierarchy
* Root
  * App
    * SideBar
    * NavBar
    * Main Content
    * Player

***


### Splash Screen
* `/`
* Link to `/signup` and `/login`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/Splash.png)

### Login
* `/login`
*  `SessionContainer` + `SessionForm`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/login.png)

### Sign Up
* `/signup`
*  `SessionContainer` + `SessionForm`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/signup.png)

### Playlists
* `/collection/playlists`
* `PlaylistsContainer` + `FollowedPlaylistsContainer` + `PlaylistsComponent`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/playlists.png)

### Artists
* `/collection/artists`
* `ArtistsIndexContainer` + `ArtistIndex` + `ArtistIndexItem`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/artists.png)

### Albums
* `/collection/albums`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/albums.png)

### Songs
* `/collection/tracks`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/songs.png)

### Playlist Show Page
* `/collection/playlists/:playlist_id`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/playlist%20show.png)

### New Playlist
* `/collection/playlists/new`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/new%20playlist.png)

### Player
* Common for all screens
* `NowPlayingComponent`
  * Song `name` + `artist` name + `ProgressBarComponent`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/Player.png)

### Search
* `/search`
* `SearchbarContainer` + `Searchbar` + `SearchResults`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/search.png)

### Browse
* `/browse`
* Presents list of all songs that a user can add to their collection/library
  * `SongsIndexContainer` + `SongsIndex` + `SongsIndexItem`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/Browse.png)

### Log Out
* `DELETE /api/session`
![](https://github.com/srac1777/Audify/blob/master/wiki/wireframes/Log%20out.png)

