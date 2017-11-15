A move object in transmission might look something like this:
```js
{
  player: String, // References the originating player by playerId
  card: Number, // References the card to be played by its number (could use a const here for ease of reading)
  chosenPlayer: String || undefined, // References the player chosen by the originating player if applicable for this card
  guessedCard: Number || undefined // References the card guessed by the player (only applies for the "Guard" card)
}
```