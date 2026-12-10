# Asteroids (Boot.dev)

A Python clone of the classic Asteroids arcade game built with Pygame: steer a ship, shoot the asteroids that drift in from the screen edges and split them before one of them hits you.

![Type: Course project](https://img.shields.io/badge/Type-Course%20project-blue)
![Status: Finished](https://img.shields.io/badge/Status-Finished-brightgreen)
![Category: Software](https://img.shields.io/badge/Category-Software-purple)
![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Pygame 2.6.1](https://img.shields.io/badge/Pygame-2.6.1-green)

![Asteroids poster: a triangular ship shooting at white circular asteroids on a black screen](project_poster.png)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [Project structure](#structure)
- [File guide](#files)
- [Installation and setup](#setup)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

This is the capstone project of Boot.dev's **"Build Asteroids with Pygame"** course. I built it to practise **object-oriented programming** and the fundamentals of a **game loop** in Python: classes and inheritance, sprite groups, vectors, collisions and frame-rate-independent movement.

<a id="operation"></a>
## ⚙️ How It Works

- The window is 1280 × 720 px and the game runs at 60 FPS.
- You fly a white triangular ship from the centre of the screen.
- Every 0.8 s a new asteroid enters from a random screen edge, with a random speed and a slightly random direction.
- Hitting an asteroid with a bullet **splits** it into two smaller, faster asteroids flying apart at mirrored angles. The smallest asteroids just disappear.
- If an asteroid touches the ship, the game prints **"Game Over!"** and closes.

| Key | Action |
| --- | --- |
| `W` / `S` | Move forward / backward |
| `A` / `D` | Rotate left / right |
| `Space` | Shoot (one shot every 0.3 s) |

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| Python 3.13 + `uv` | Language and project/dependency manager | Set up the project with `pyproject.toml` and `uv.lock` |
| Pygame 2.6.1 | Window, drawing, input, clock | Wrote the game loop, drawing and keyboard handling |
| `pygame.sprite.Group` | Keeps track of what must be updated and drawn | Registered each class in its groups through a `containers` attribute |
| `pygame.Vector2` | Positions, velocities, rotation | Used vector rotation for ship heading, bullets and asteroid splitting |
| `logger.py` | Writes game state and events to `.jsonl` files | Called `log_state()` / `log_event()` at the key points of the loop |

### 🔍 Engineering Spotlight: Inheritance and sprite groups

**Why I used it:** the ship, the bullets and the asteroids all need a position, a velocity, a radius, an `update()` and a `draw()`. Writing that logic three times would make the game harder to change.

**Implementation:**
- [`CircleShape`](circleshape.py) is the base class. It stores position, velocity and radius and provides `collides_with()`, a simple circle-vs-circle distance check.
- `Player`, `Asteroid` and `Shot` inherit from it and override only `update()` and `draw()`.
- In [`main.py`](main.py) each class is assigned to sprite groups (`updatable`, `drawable`, `asteroids`, `shots`). New objects add themselves automatically, so the main loop simply calls `updatable.update(dt)` and draws everything in `drawable`.
- Movement is multiplied by `dt` (time since the last frame), so speed does not depend on the frame rate.

<a id="structure"></a>
## 🔧 Project Structure

```
main.py ── game loop (60 FPS)
   ├── updatable.update(dt) ──▶ Player (input, move, shoot) · Asteroid (drift) · Shot (fly) · AsteroidField (spawn)
   ├── drawable.draw(screen)
   └── collision checks
         ├── Shot  × Asteroid ──▶ asteroid.split(), shot.kill()
         └── Player × Asteroid ──▶ Game Over
```

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`main.py`](main.py) | Entry point: game loop, sprite groups and collision checks |
| [`circleshape.py`](circleshape.py) | Base class shared by all game objects |
| [`player.py`](player.py) | Ship shape, controls, movement and rate-limited shooting |
| [`asteroid.py`](asteroid.py) | Asteroid drawing, movement and splitting |
| [`asteroidfield.py`](asteroidfield.py) | Spawns asteroids from the four screen edges |
| [`shot.py`](shot.py) | Bullet object |
| [`constants.py`](constants.py) | Screen size, speeds, radii, spawn rate and cooldown |
| [`logger.py`](logger.py) | Logs game state and events to `game_state.jsonl` / `game_events.jsonl` |
| `project_poster.png` | Project poster |

<a id="setup"></a>
## 🚀 Installation and Setup

**Requirements:** Python 3.13 and [`uv`](https://docs.astral.sh/uv/) (or `pip`).

1. **Prepare:** clone the repository.
   ```bash
   git clone https://github.com/lucahardonk/Asteroids_boot.dev.git
   cd Asteroids_boot.dev
   ```
2. **Configure:** install the dependencies (`uv sync`, or `pip install pygame==2.6.1`).
3. **Run:**
   ```bash
   uv run main.py
   ```
4. **Verify:** a black 1280 × 720 window opens with the ship in the centre, and asteroids start drifting in from the edges.

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** wrote the game following the Boot.dev course steps.
- The course and the project idea come from [Boot.dev](https://www.boot.dev/). The `logger.py` helper is part of the course material and is used to check the game's behaviour.

<a id="future"></a>
## 🔭 Future Work

- **What I'd add:** a score counter, multiple lives and screen wrap-around, so that a game doesn't end at the first hit.
- **What I'd do differently:** the game currently closes with `sys.exit()` on Game Over. A proper game-over screen with a restart option would be a better experience.
