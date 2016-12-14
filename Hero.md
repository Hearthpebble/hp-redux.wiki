## State
```javascript
"byId":{
    "heroId":{
       "id": heroId,
       "character": "Mage" | "Paladin" | "Druid" | ... ,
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
        "character": "Mage" | "Paladin" | "Druid" | ... ,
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
#### Initial
```javascript
"byId":{}
```
## Actions