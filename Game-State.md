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
  open: true || undefined // This will be unset if the game is active, or true if awaiting players.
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