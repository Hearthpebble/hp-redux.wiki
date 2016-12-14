## State
```javascript
"byId":{
    "playerId":{
        "playerId": Integer,
        "hero": heroId,
        "deck": [deckCardId, deckCardId, ...],
        "hand": [cardId, cardId, ...],
        "graveyard": [cardId, cardId, ...],
        "secrets": [secretId, secretId, ...],
        "effects": [effectId, effectId],
        "auras": [auraId, auraId],
        "minions": [minionId, minionId, ...],
        "mana": Integer,
        "maxMana": Integer,
        "name": String
    },
    "playerId":{
        "playerId": Integer,
        "hero": heroId,
        "deck": [deckCardId, deckCardId, ...],
        "hand": [cardId, cardId, ...],
        "graveyard": [cardId, cardId, ...],
        "secrets": [secretId, secretId, ...],
        "effects": [effectId, effectId],
        "auras": [auraId, auraId],
        "minions": [minionId, minionId, ...],
        "mana": Integer,
        "maxMana": Integer,
        "name": String
    }
}
```
`card_name` and `secret_name` are just string representation of the card's name in English.

`deck` contains a list of DeckCard objects

`graveyard` should contain a list of cards which  but have been played or discarded.

` effects` should contain a list of Effects active on this player. (See [Tag Format] for more details)

` auras` should contain a list of Auras currently affecting this player. (See [Tag Format] for more details)

`mana` and `max_mana` specify how much mana the player has this moment, and what their maxmimum mana are, respectively.

`name` is the name of this player.

#### Initial
```javascript
"byId":{}
```

## Actions