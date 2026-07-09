# Pac-Man: Multiplication Mayhem (packman3)

A browser-based Pac-Man style game built with HTML5 Canvas and JavaScript.

## Files
- `packman3.html` - Main game file (contains HTML, CSS, and JavaScript)
- `styles.css` - Optional shared styles used by other files in this folder

## Features
- Classic Pac-Man inspired gameplay
- Multiple maze layouts (rotating by level)
- Dot and power-pellet collection
- Ghost AI with different behavior types
- Power mode (eat frightened ghosts)
- Ghost split mechanic (eaten ghosts can respawn/split, up to a max)
- Score, level, lives, and ghost counter UI
- Particle effects, screen shake, and sound effects
- Mobile support (touch/swipe + on-screen controls)
- Auto-pilot/pathfinding assistance for Pac-Man movement

## How to Run
1. Open `packman3.html` in a web browser.
2. Click **START GAME**.

No build tools or installation are required.

## Controls
### Keyboard
- Arrow keys: Move Pac-Man
- `W`, `A`, `S`, `D`: Move Pac-Man

### Mobile
- Swipe on the game canvas
- Or use the on-screen directional buttons

## Gameplay Rules
- Eat dots to increase score.
- Eat power pellets to enter power mode and chase ghosts.
- Avoid normal ghosts or lose a life.
- Clear all dots and power pellets to complete the level.
- Ghost count can increase during play due to split behavior.

## Notes
- The game auto-starts from the menu on initial load.
- Designed for desktop and mobile viewports.

## Customization Ideas
- Tune ghost speed progression by level
- Add pause/resume and mute buttons
- Add high-score persistence (localStorage)
- Add level selector and difficulty modes
