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
#### Initial
```javascript
"byId":{}
```

## Actions