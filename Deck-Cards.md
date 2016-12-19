## State

```javascript
"deckCardsByIds":{
    "deckCardId": {
        "id": deckCardId
        "cardId": cardId,
        "used": Boolean
    },
    ...
}
```
`used` signifies if the card has already been drawn or not

This is basically a wrapper to a card so we don't have to mutate the cards themselves.

#### Initial
```javascript
{}
```

## Actions