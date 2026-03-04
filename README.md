# MemoryGame_Giphy

## About the game

This interactive memory game allows players to customize their experience by selecting a specific theme. Each card features a unique Giphy animation, and the objective is to successfully identify and match all pairs to win the game.

## Rules and Logic

- Dynamic Theme Selection: Players can search for any topic via the search bar to generate a custom-themed board.
- Automated Deck Shuffling: The game fetches and shuffles a deck of Giphy-based cards based on the player's selected theme.
- Paired Deck Logic: Each deck is generated to ensure every card has a corresponding match.
- Interactive Gameplay: Clicking a card triggers a flip animation, with a system constraint allowing only two cards to be visible at once.
- Smart Match Handling: It evaluates card pairs; matching cards remain visible and are highlighted in green, while unmatched pairs are flipped back after a brief delay.
- Session Control: Users can reset the game at any time using the restart functionality.
