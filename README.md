
# Asteroids Game

A 2D arcade-style space shooter built with Python and Pygame.

Control a spaceship, dodge incoming asteroids and destroy them
while trying to survive as long as possible.

This project was developed as part of the Boot.dev learning path,
with a focus on object-oriented programming and game development fundamentals.

## Gameplay

![Asteroids gameplay](docs/gameplay.gif)

## Features

- Spaceship movement and rotation.
- Random asteroid spawning.
- Shooting mechanics with a firing cooldown.
- Asteroids that split into smaller pieces when hit.
- Collision detection between game objects.
- Frame-rate-independent movement using delta time.
- Game state and event logging.
- Modular, object-oriented architecture.

## Technologies

- Python 3.13
- Pygame 2.6.1
- uv
- Git and GitHub

## Getting Started

### Requirements

- Python 3.13
- [uv](https://docs.astral.sh/uv/)

### Installation

Clone the repository:

```bash
git clone https://github.com/nicod212/asteroids-game.git
cd asteroids-game
```

Install the project dependencies:

```bash
uv sync
```

Run the game:

```bash
uv run main.py
```

## Controls

| Key | Action |
| --- | --- |
| W | Move forward |
| S | Move backward |
| A | Rotate left |
| D | Rotate right |
| Space | Shoot |

The game ends when the spaceship collides with an asteroid.

## Project Structure

```text
asteroids-game/
├── docs/
│   └── gameplay.gif
├── uv.lock
├── main.py           # Main game loop
├── player.py         # Player movement and shooting
├── asteroid.py       # Asteroid behavior and splitting
├── asteroidfield.py  # Asteroid spawning
├── circleshape.py    # Base class and collision 
detection
├── shot.py           # Projectile behavior
├── constants.py      # Game configuration
├── logger.py         # Game state and event logging
├── pyproject.toml    # Project configuration and dependencies
├── .gitignore
└── README.md
```

## What I Learned

- Object-oriented programming in Python.
- Inheritance and polymorphism.
- Game loops and delta time.
- Collision detection.
- Vector-based movement.
- Event handling and sprite management.
- Modular code organization.

## Future Improvements

- [ ] Score system.
- [ ] Player lives and health.
- [ ] Start and game-over screens.
- [ ] Increasing difficulty.
- [ ] Screen wrapping.
- [ ] Sound effects and visual improvements.
- [ ] High score persistence.

## Acknowledgments

This project was developed as part of the
[Boot.dev](https://www.boot.dev/) curriculum.
