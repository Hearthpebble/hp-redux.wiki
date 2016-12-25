## State

```javascript
"currentSequenceId": Integer,
"minionsById":{
    "minionId":{
        "id": minionId,
        "name": String,
        "sequenceId": Integer,
        "maxHealth": Integer,
        "health": Integer,
        "attack": Integer,
        "divineShield": Boolean,
        "exhausted": Boolean,
        "alreadyAttacked": Boolean,
        "windfuryUsed": Boolean,
        "frozenFor": Integer,
        "effects": [effectId, effectId, ...]
        "auras": [auraId, auraId, ...]
    },
    "minionId":{
        "id": minionId,
        "name": String,
        "sequenceId": Integer,
        "maxHealth": Integer,
        "health": Integer,
        "attack": Integer,
        "divineShield": Boolean,
        "exhausted": Boolean,
        "alreadyAttacked": Boolean,
        "windfuryUsed": Boolean,
        "frozenFor": Integer,
        "effects": [effectId, effectId, ...]
        "auras": [auraId, auraId, ...]
    },
    ...
}
```

Most properties are fairly self explanatory, and `frozenFor`, `windfuryUsed` and `alreadyAttacked` work similarly to how they work for `Hero`.

`sequenceId` is an integer that indicates when this minion was created, for the purpose of executing deathrattles.

`attack` represents the base attack of the minion, without any buffs.  These buffs are included in `auras`

#### Initial
```javascript
{
  currentSequenceId: 0,
  minionsById: {}
}
```

## Actions