---
# Audify Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/browse` - list of all songs that can be saved
+ `/collection/playlists` - created and following playlists
+ `/collection/tracks` - saved songs
+ `/collection/artists` - saved song's artists
+ `/collection/albums` - saved song's albums
+ `/collection/playlists/new` - create a playlist
+ `/collection/playlists/:playlist_id` - playlist show
+ `/collection/artists/:artist_id` - artist show
+ `/collection/albums/:album_id` - album show
+ `/search` - search

---

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `sessions`
+ `POST /api/session` - sign in
+ `DELETE /api/session` - log out

### `songs`
+ `GET /api/songs` - returns relevant songs (filtered by `data`/`params`)

### `playlists`
+ `GET /api/playlists` - all playlists
+ `GET /api/playlists/:playlist_id` - playlist show
+ `POST /api/playlists` - creates a playlist
+ `PATCH /api/playlists/:playlist_id` - edit a playlist
+ `DELETE /api/playlists/:playlist_id` - remove a playlist

### `artists`
+ `GET /api/artists/:artist_id` - artist show

### `albums`
+ `GET /api/albums/:album_id` - album show

### `followed playlists`
+ `GET /api/followed_playlists/` - all user followed playlists
