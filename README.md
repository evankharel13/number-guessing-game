# Number Guessing Game

Welcome to the Number Guessing Game! This is a simple console-based game where players try to guess a randomly generated number within a certain range. 

## Project Structure

The project is organized as follows:

```
number-guessing-game
├── src
│   ├── game.py        # Contains the main game logic
│   ├── player.py      # Defines the Player class
│   └── utils.py       # Utility functions for the game
├── tests
│   ├── test_game.py   # Unit tests for game logic
│   └── test_player.py # Unit tests for Player class
├── requirements.txt    # Project dependencies
├── README.md           # Project documentation
└── main.py            # Entry point for the game
```

## How to Run the Game

1. **Clone the repository**:
   ```
   git clone <repository-url>
   cd number-guessing-game
   ```

2. **Install dependencies**:
   Make sure you have Python installed. Then, install the required packages using:
   ```
   pip install -r requirements.txt
   ```

3. **Run the game**:
   Start the game by executing:
   ```
   python main.py
   ```

## Game Rules

- The game will generate a random number within a specified range.
- Players will have a limited number of attempts to guess the number.
- After each guess, the game will provide feedback indicating whether the guess was too high, too low, or correct.

## Contributing

Feel free to contribute to this project by submitting issues or pull requests. Your feedback and contributions are welcome!

## License

This project is open-source and available under the MIT License.