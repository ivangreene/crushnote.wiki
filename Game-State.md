A full (on the server) game state may look something like this:
```js
{
  playerOrder: [...playerIds], // The order the game will be played. This array stores the keys
                               // to the `players` object.
  players: {
    playerId: {
      eliminated: Boolean,
      active: Boolean, // The player who is currently drawing/making their move
      hand: card,
      discarded: [...cards] // Played cards are unshifted, discarded are pushed
    },  
    ... 
  },
  cards: {
    deck: [...cards],
    played: [...cards],
    excluded: card // This is the card that is set out at the beginning of the round
  },
  open: Boolean, // This will be true if the game is awaiting players, false if the game has started
  completed: Boolean
}
```

The state that any client sees will exclude the `hand` field from all players except their own, and no client will see the `excluded` card.

The cards can be represented something like this for code readability:
```js
const PRINCESS = 8,
      COUNTESS = 7,
          KING = 6,
        PRINCE = 5,
      HANDMAID = 4,
         BARON = 3,
        PRIEST = 2,
         GUARD = 1;
```