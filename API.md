**Lobby**

```javascript
Type: [POST]
Path: '/lobby'
Body: Lobby
Response: Lobby
// Creates a lobby in the database with the admin user.
```
```javascript
Type: [POST]
Path: '/lobby/:id/user'
Response: Lobby
// Generates a new user in the lobby and returns the current lobby.
```
```javascript
Type: [PATCH]
Path: '/lobby/:id'
Body: Lobby ('status' property)
Response: Lobby
// Starts the game for all players in a lobby.
```
