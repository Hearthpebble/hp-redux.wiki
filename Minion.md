## State

```javascript
"byId":{
    "minionId":{
        "id": minionId,
        "name": String,
        "sequenceId": Integer,
        "position": Integer,
        "damage": Integer,
        "maxHealth": Integer,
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
        "position": Integer,
        "damage": Integer,
        "maxHealth": Integer,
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

Most properties are fairly self explanatory, and `frozen_for`, `windfury_used` and `already_attacked` work similarly to how they work for `Hero`.

`sequence_id` is an integer that indicates when this minion was created, for the purpose of executing deathrattles.  See the discussion in the `Game` object.

`position` is a zero based index of where the minion is on the board.

`damage` is used instead of Health because of the interplay between auras and health.

`attack` represents the base attack of the minion, without any buffs.  These buffs are included in `auras`

#### Initial
```javascript
"byId":{}
```

## Actions