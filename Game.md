## Game Object
```javascript
{
    "players": [Player, Player]
    "active_player": Integer
    "current_sequence_id": Integer
}
```
`current_sequence_id` is an integer to keep track of when minions are created.  Each time a new minion is placed, `current_sequence_id` is incremented, and the minion's `sequence_id` is set to the new value.  This allows for proper execution of deathrattles.

## Actions