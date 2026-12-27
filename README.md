# Snake Game

The classic arcade game, built from scratch in Python with Tkinter. Guide the snake to the food, grow longer, and avoid hitting the walls or yourself.

## Features

- **Smooth keyboard controls** that prevent the snake from reversing into itself
- **Live score** that updates each time you eat
- **Collision detection** for the walls and the snake's own body
- **Quick restart** by clicking the game board
- **Visual feedback:** the snake picks up a gold segment whenever it eats

## Controls

| Input | Action |
| --- | --- |
| Left mouse click | Start or restart the game |
| `W` | Up |
| `A` | Left |
| `S` | Down |
| `D` | Right |

## Run it locally

You'll need **Python 3.11 or earlier** with Tkinter, which is included in most Python installations. The game doesn't support Python 3.12 or newer yet.

```bash
git clone https://github.com/ABarqawi9/Snake-Game.git
cd Snake-Game
python3.11 snakeGame.py
```

If you use a different version, replace `python3.11` with your own command. On Windows, use `py -3.11 snakeGame.py`.

## Customize it

Change the constants at the top of `snakeGame.py` to adjust the game:

| Setting | What it controls |
| --- | --- |
| `SPEED` | Delay between moves in milliseconds (lower is faster) |
| `GAME_WIDTH`, `GAME_HEIGHT` | Size of the board |
| `SPACE_SIZE` | Size of each grid square |
| `SNAKE_COLOR`, `FOOD_COLOR`, `BACKGROUND_COLOR` | Colors |

## Possible improvements

- Support Python 3.12 and newer
- Save high scores between games
- Add difficulty levels
- Add sound effects and obstacles

## Author

**Abdelrahman Barqawi** · [GitHub](https://github.com/ABarqawi9)
