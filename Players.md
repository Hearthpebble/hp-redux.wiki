## State
```javascript
"byId":{
    1:{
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
    2:{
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