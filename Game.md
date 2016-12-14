## State
```javascript
{
    "players": [Player, Player]
    "activePlayer": Integer
    "currentSequenceId": Integer
}
```


* `activePlayer` is the index of the player whose turn it is
* `currentSequenceId` is an integer to keep track of when minions are created.  Each time a new minion is placed, `currentSequenceId` is incremented, and the minion's `sequenceId` is set to the new value.  This allows for proper execution of deathrattles.


#### Initial
```javascript
{
    "players": [Player, Player]
    "activePlayer": Integer
    "currentSequenceId": Integer
}
```
## Actions