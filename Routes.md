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
+ `collection/playlists/:playlistId` - playlist show
+ `collection/artists/:artistId` - artist show
+ `collection/albums/:albumId` - album show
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
+ `GET /api/playlists/:id` - playlist show
+ `POST /api/playlists` - creates a playlist
+ `PATCH /api/playlists/:id` - edit a playlist
+ `DELETE /api/playlists/:id` - remove a playlist

### `artists`
+ `GET /api/artists/:id` - artist show

### `albums`
+ `GET /api/albums/:id` - album show

### `followed playlists`
+ `GET /api/fplaylists/` - all followed playlists
