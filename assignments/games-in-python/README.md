
# 📘 Assignment: Games in Python

## 🎯 Objective

Build a complete Hangman word-guessing game using Python strings, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️ Set Up the Game

#### Description
Create a Hangman game that chooses a word and lets the player reveal it by guessing letters.

#### Requirements
Completed program should:

- Store at least 10 words in a predefined list.
- Use Python's `random` module to select one word for each game.
- Ask the player to guess a letter with `input()`.
- Convert guesses to lowercase so that letter matching is consistent.

### 🛠️ Track and Display Progress

#### Description
Show the player's current progress and track the letters and attempts remaining after every guess.

#### Requirements
Completed program should:

- Display unguessed letters as underscores and guessed letters in their correct positions, such as `_ _ t h _ _`.
- Track each incorrect guess and reduce the remaining attempts.
- Let the player know when they enter a letter they have already guessed.
- Display the guessed letters and the number of incorrect guesses remaining after each turn.

### 🛠️ Finish the Game

#### Description
End the game after the player wins or runs out of attempts, then display a clear result.

#### Requirements
Completed program should:

- Congratulate the player and reveal the complete word when every letter has been guessed.
- Display a loss message and the hidden word when the player has no attempts remaining.
- Ask the player whether they want to play again.
