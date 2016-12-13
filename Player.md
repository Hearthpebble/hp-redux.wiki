## Player Object
```javascript
{
    "player_id": Integer,
    "hero": Hero,
    "deck": [DeckCard, DeckCard, ...],
    "hand": [card_name, card_name, ...],
    "graveyard": [card_name, card_name, ...],
    "secrets": [secret_name, secret_name, ...],
    "effects": [Effect, Effect],
    "auras": [Aura, Aura],
    "minions": [Minion, Minion, ...],
    "mana": Integer,
    "max_mana": Integer,
    "name": String
}
```

## Actions