**Lobby**

```javascript
Key: 'user-added'
Message: User
// Sent to all users in a lobby when a user is added to it.
```

**Round**
```javascript
Key: 'game-start'
// Sent from the admin when the game is started. Will start the first round of the game.
```
```javascript
Key: 'round-started'
Message: char
// Sent to all users in a lobby when a round has started with the letter of the round.
```
```javascript
key: 'round-finished'
Message: Lobby
// Sent to all users in a lobby when a round has ended from a user or the time limit.
```