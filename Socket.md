**Lobby**

```javascript
Key: 'join-lobby'
Message: userId, lobbyId
// Sent from a user in order to join all messaging for a lobby.
```
```javascript
Key: 'user-added'
Message: User
// Sent to all users in a lobby when a user is added to it.
```
```javascript
Key: 'game-start'
// Sent from the admin when the game is started. Will start the first round of the game.
```

**Round**
```javascript
Key: 'round-started'
Message: char
// Sent to all users in a lobby when a round has started with the letter of the round.
```
```javascript
Key: 'round-finished'
Message: char
// Indicates that a round has finished. Sent from any user to indicate such, or sent from the server to all users if this event has been sent to it or the time limit from the round has occured. The char is the round letter of the round that has finished. The letter has to be sent in both directions.
```
```javascript
Key: 'user-round-data'
Message: Answer[]
// Sent from a user once the round has finished.
```
```javascript
Key: 'round-info'
Message: UserRound[]
// Sent from the server once all players have turned in their round data.
```

**Review**
```javascript
Key: 'answer-disliked'
Message: Answer, userId
// Sent from a user to the server once a user dislikes an answer.
```
```javascript
Key: 'answer-liked'
Message: Answer, userId
// Sent from a user to the server once a user likes an answer again.
```
```javascript
Key: 'user-ready'
// Sent from a user to the server once the user is ready to begin the next round. Forwarded to all users in the lobby.
```

**Ranking**
```javascript
Key: 'game-finished'
Message: Ranking
// Sent from the server once all rounds have been completed.
```