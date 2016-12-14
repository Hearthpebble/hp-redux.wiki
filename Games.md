## State
```javascript
{
    "byId":{
        "id": gameId,
        "players": [playerId, playerId],
        "activePlayer": Integer,
        "currentSequenceId": Integer
    },
    "allIds": [gameId, gameId, ...]
}
```


* `activePlayer` is the index of the player whose turn it is
* `currentSequenceId` is an integer to keep track of when minions are created.  Each time a new minion is placed, `currentSequenceId` is incremented, and the minion's `sequenceId` is set to the new value.  This allows for proper execution of deathrattles.


#### Initial
```javascript
{
    "players": []
    "activePlayer": 0
    "currentSequenceId": 0
}
```
## Actions
* `ADD_PLAYER`