# Asteroids Game

A Python implementation of the classic Asteroids game using Pygame.

## Game Overview

This is a fully-featured Asteroids game where players control a triangular spaceship that can move, rotate, and shoot to destroy incoming asteroids. The game features proper collision detection, asteroid splitting mechanics, and a sprite-based architecture.

## Current Game Features

### Player Controls
- **Arrow Keys**: Move and rotate the spaceship
  - `LEFT/RIGHT`: Rotate the ship
  - `UP`: Move forward
  - `DOWN`: Move backward
- **SPACE**: Shoot projectiles at asteroids

### Game Mechanics
- **Asteroid Spawning**: Asteroids continuously spawn from the edges of the screen
- **Collision Detection**: 
  - Player-asteroid collisions end the game
  - Shot-asteroid collisions destroy asteroids
- **Asteroid Splitting**: Large asteroids split into smaller ones when hit
- **Shooting System**: 
  - Projectiles spawn from the ship's tip
  - Cooldown system prevents rapid firing
  - Shots have a defined lifetime

### Visual Elements
- **Player**: White triangular spaceship
- **Asteroids**: White circular/irregular shapes (various sizes)
- **Shots**: Small white circles
- **Background**: Black screen with white objects

## Technical Architecture

### Object-Oriented Design
The game uses a sprite-based architecture with the following core classes:

- **`CircleShape`**: Base class for all circular game objects
- **`Player`**: Player-controlled spaceship
- **`Asteroid`**: Destructible asteroid objects
- **`Shot`**: Projectile objects fired by the player
- **`AsteroidField`**: Manages asteroid spawning and behavior

### Game Loop Structure
```python
# Main game loop (main.py)
while True:
    # Handle events
    # Update all game objects
    # Check collisions
    # Render all objects
    # Control frame rate
```

### Sprite Groups
The game organizes objects using Pygame sprite groups:
- `updatable`: All objects that need position/physics updates
- `drawable`: All objects that need to be rendered
- `asteroids`: Asteroid-specific group for targeted operations
- `shots`: Shot-specific group for targeted operations

## Configuration

Game parameters can be modified in `constants.py`:

```python
# Screen settings
SCREEN_WIDTH = 1280
SCREEN_HEIGHT = 720

# Player properties
PLAYER_RADIUS = 20
PLAYER_TURN_SPEED = 300  # degrees per second
PLAYER_SPEED = 200

# Asteroid settings
ASTEROID_MIN_RADIUS = 20
ASTEROID_KINDS = 3
ASTEROID_SPAWN_RATE_SECONDS = 0.8

# Shooting mechanics
SHOT_RADIUS = 5
PLAYER_SHOOT_SPEED = 500
SHOT_LIFETIME = 1.0
PLAYER_SHOOT_COOLDOWN_SECONDS = 0.3
```

## File Structure

```
asteroids/
├── main.py              # Main game loop and initialization
├── player.py            # Player ship implementation
├── asteroid.py          # Asteroid class and splitting logic
├── asteroidfield.py     # Asteroid spawning and management
├── shot.py              # Projectile class
├── circleshape.py       # Base class for circular game objects
├── constants.py         # Game configuration constants
├── logger.py            # Event logging and debugging
└── README.md           # This documentation
```

## Installation & Running

### Requirements
- Python 3.7+
- Pygame

### Run the Game
```bash
python main.py
```

### Development Features
- **Event Logging**: The game includes comprehensive logging via `logger.py`
- **State Tracking**: Game state is logged for debugging and analysis
- **Event Recording**: Player actions and collisions are recorded to `game_events.jsonl`

## Recent Updates

- **Fixed Shooting System**: Shots now properly spawn from ship tip and move independently
- **Implemented Collision Detection**: Proper collision handling between all game objects
- **Added Asteroid Splitting**: Large asteroids break into smaller ones when destroyed
- **Enhanced Event System**: Comprehensive logging and event tracking

## Game Over Conditions

The game ends when the player collides with any asteroid. The current implementation displays "Game over!" and exits the program.

## Future Enhancements

Potential improvements for future development:
- Score tracking and display
- Multiple lives system
- Power-ups and special weapons
- Level progression with increasing difficulty
- Sound effects and music
- Pause functionality
- High score persistence