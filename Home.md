# **Welcome to the Guess_the_word Game!**

**`Overview`**
The Word Guessing Game is a fun and interactive game where players attempt to guess a hidden word by entering individual letters or the entire word. The game provides hints and tracks your score based on your guesses.

**Setup Instructions**
To get started with the Word Guessing Game, follow these steps:

Prerequisites
Python 3.6 or higher
Streamlit library

Run the application
Cd "C:\Users\hemav\OneDrive\Documents\Guessing_the_word"

_Install Required Libraries_
pip install streamlit

_Running the Game_
To start the game, run the following command in your terminal:
streamlit run app.py
  ![]("C:\Users\hemav\OneDrive\Pictures\Screenshots\Screenshot 20

This will open a new tab in your web browser with the game interface.
![]("C:\Users\hemav\OneDrive\Pictures\Screenshots\Screenshot (228).png")24-06-14 191909.png")

## How to Play
**Game Start**

When the game starts, a random word is chosen and displayed with underscores representing the hidden letters, except for one revealed hint letter.
You have a limited number of attempts to guess the word.
Making a Guess

Enter a single letter or the entire word in the text input box.
Click the "Guess" button to submit your guess.

Game Feedback
The game will inform you if the guessed letter is in the word or not.
Correct guesses will reveal the letter(s) in the word.
Incorrect guesses will decrease the number of attempts left.
Winning and Losing

If you guess the entire word correctly, you win and your score is displayed.
If you run out of attempts, the game ends and the word is revealed.
