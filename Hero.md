## State
```javascript
"byId":{
    "heroId":{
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