## State
```javascript
"heroesById":{
    "heroId":{
       "id": heroId,
       "playerClass": "Mage" | "Paladin" | "Druid" | ... ,
       "weapon": weaponId,
       "health": Integer,
       "armor": Integer,
       "attack": Integer,
       "immune": Boolean,
       "frozenFor": Integer,
       "usedWindfury": Boolean,
       "alreadyAttacked": Boolean,
       "effects": [effectId, effectId, ...]
       "auras": [auraId, auraId, ...]
     },
     "heroId":{
        "id": heroId,
        "playerClass": "Mage" | "Paladin" | "Druid" | ... ,
        "weapon": weaponId,
        "health": Integer,
        "armor": Integer,
        "attack": Integer,
        "immune": Boolean,
        "frozenFor": Integer,
        "usedWindfury": Boolean,
        "alreadyAttacked": Boolean,
        "effects": [effectId, effectId, ...]
        "auras": [auraId, auraId, ...]
    }
}
```

Most properties are fairly self explanatory.  `frozen_for` is an integer that specifies how many of the player's turns this hero will be frozen for.  If the hero is frozen on the owning player's turn, then it will be frozen for the remainder of that turn, and the next one, so `frozen_for` will be `2`.  If it is frozen on the opposing player's turn, then `frozen_for` will be `1`.  At the end of the owning player's turn, `frozen_for` will be decremented, until it is 0, and the hero is no longer frozen.

If a hero has windfury, then the first time the hero attacks in a turn, `used_windfury` will be set to `True`.  The second time, `already_attacked` will be set to `True`.  This gives a way to know if a player can still attack.

#### Initial
```javascript
{}
```
## Actions