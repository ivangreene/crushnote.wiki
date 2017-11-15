#### Format:
- `Input/options`: anything required from the user to execute this card.
- `Restrictions`: reasons to reject this card from being played.
- `Actions`: how the state should be transformed and/or events to emit to players.

### 8 - Princess:
- Lose if discarded:
  - Easy to implement, eliminate player from the round if they choose to play this. Maybe warn if they try to play it.
```
Input/options: none
Restrictions: none
Actions: player is immediately eliminated
```

### 7 - Countess:
- Must be played if you have a King or Prince in hand:
  - Conditionally based on this card being in hand with a King or Prince, it must be discarded.
```
Input/options: none
Restrictions: none
Actions: none
```

### 6 - King:
- Trade hands with a player of your choice:
  - Allow the player to choose another player and perform a swap with them.
```
Input/options: chosen player
Restrictions: cannot be played if Countess is in hand. Cannot choose a player who last played "Handmaid"
Actions: swap hand with the chosen player
```

### 5 - Prince:
- Choose a player and they must discard their hand and draw a new card:
  - Allow the player to choose another player and force them to discard and draw a new card.
```
Input/options: chosen player
Restrictions: cannot be played if Countess is in hand. Cannot choose a player who last played "Handmaid"
Actions: chosen player discards their current card and gets a new one
```

### 4 - Handmaid:
- You cannot be chosen as part of the effects of other players' cards until the start of your next turn:
  - Disallow other players from choosing this player as the target of their play until this player starts their next turn.
```
Input/options: none
Restrictions: none
Actions: protects this player from being chosen by another player until this player's next move
```

### 3 - Baron:
- Choose another player and secretly compare cards with them. The player with the lower number is out of the round:
  - Allow the player to choose another player and compare the cards, eliminating the player with the lowest card (a tie eliminates no one).
```
Send to all users: {attacker: User1, victim: User2, visibleCard: X}
```
```
Input/options: chosen player
Restrictions: cannot choose a player who last played "Handmaid"
Actions: eliminate either this player or the chosen player based on who has the lower numbered card
```

### 2 - Priest:
- Choose one other player and see their hand:
  - For this one specifically we'll need to transmit a message about one other player's hand to the player who played this card.
```
Input/options: chosen player
Restrictions: cannot choose a player who last played "Handmaid"
Actions: send the hand of the chosen player to the player who played this card
```

### 1 - Guard:
- Choose a player and guess their card in hand (can't guess Guard). If correct, that player is eliminated from the round:
  - Allow the player to choose another player and make a guess at their card. Compare that player's card to the chosen card and eliminate them if it is a match.
```
Input/options: chosen player, guess of their card
Restrictions: cannot choose a player who last played "Handmaid", guessed card: 2 <= card <= 8
Actions: if the guess matches the chosen player's card, the chosen player is eliminated. Otherwise nothing happens
```