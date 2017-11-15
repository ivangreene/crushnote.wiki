A full (on the server) game state may look something like this:
```js
{
  players: [
    {   
      playerId: String,
      eliminated: Boolean,
      hand: card3,
      lastPlayed: card5
    },  
    ... 
  ],  
  cards: {
    deck: [card1, card3, card7, card5, ...],
    played: [card3, card6, card1, ...],
    excluded: card6 // This is the card that is set out at the beginning of the round
  }
}
```

The state that any client sees will exclude the `hand` field from all players except their own.