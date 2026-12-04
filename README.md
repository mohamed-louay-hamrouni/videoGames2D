# videoGames2D — 2D platform game in C

A small 2D platform game written in **C** with **SDL 1.2**, made in a team during the first-year integrated project at ESPRIT (2021).

## Features
- Scrolling background with a camera that follows the player
- Player movement and animation
- **Pixel-perfect collision** using a collision mask
- **Mini-map** showing the player's position
- In-game **timer**
- Enemy module

## Code structure
Each team member built one module with its own test program.

| File | Role |
|---|---|
| `main.c`, `mmain.c`, `mainbackground.c`, `ou.c` | test programs, one per module |
| `perso.c` | player movement and animation |
| `background.c` | scrolling and camera |
| `collision.c` | collision with the mask |
| `minimap.c` | mini-map |
| `temps.c` | timer |
| `en.c` | enemies |

## Build (Linux)
```bash
sudo apt install libsdl1.2-dev libsdl-image1.2-dev libsdl-ttf2.0-dev
# Example: the mini-map / collision / timer test program
gcc main.c minimap.c collision.c temps.c -o game -lSDL -lSDL_image -lSDL_ttf
./game
```
