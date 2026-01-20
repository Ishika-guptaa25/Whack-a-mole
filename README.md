# Whack-a-Mole Pro

A dynamic browser-based game built with vanilla JavaScript, HTML5, and Tailwind CSS. Features progressive difficulty, combo multipliers, and persistent high scores.

## Live Demo 
https://whack-a-mole-puce.vercel.app/

## Screenshots
<img width="789" height="400" alt="image" src="https://github.com/user-attachments/assets/9261c1ba-bd8c-4c76-97d4-92341e96664e" />
<img width="789" height="400" alt="image" src="https://github.com/user-attachments/assets/b0af7539-2ef6-4c53-abe3-b02c0f216deb" />
<img width="789" height="400" alt="image" src="https://github.com/user-attachments/assets/7cfd8bdf-aaca-4a26-9232-87c6fce2401e" />


## Features

- Progressive difficulty scaling with increasing speed
- Combo multiplier system for chain hits
- 60-second timed gameplay
- Dark/Light theme toggle with persistence
- Web Audio API sound effects
- LocalStorage for high score tracking
- Fully responsive design for mobile and desktop
- Touch and mouse input support
- Confetti animations on new records

## Tech Stack

- HTML5 / CSS3 / JavaScript (ES6+)
- Tailwind CSS
- Web Audio API
- LocalStorage API

## Installation

### Quick Start

```bash
# Clone the repository
git clone https://github.com/Ishika-guptaa25/Whack-a-mole.git

# Navigate to project directory
cd Whack-a-mole

# Open in browser
open index.html
```

### Development Setup

```bash
# Install a local server (optional)
npm install -g live-server

# Run development server
live-server
```

No build process or dependencies required.

## Game Mechanics

**Scoring:**
- Base: 10 points per hit
- Combo bonus: Combo level × 5 points
- Example: 3rd consecutive hit = 10 + (2 × 5) = 20 points

**Difficulty:**
- Level increases every 100 points
- Mole spawn speed: 1200ms → 400ms (minimum)
- Combo breaks after 2 seconds or on miss

## Keyboard Shortcuts

- `Space` - Start/Pause
- `R` - Restart
- `Esc` - Close modal

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Configuration

Edit game parameters in the code:

```javascript
GAME_DURATION: 60        // Game length in seconds
BASE_MOLE_TIME: 1200     // Initial spawn speed (ms)
MIN_MOLE_TIME: 400       // Fastest spawn speed (ms)
POINTS_BASE: 10          // Base hit points
POINTS_COMBO: 5          // Combo multiplier
```

## Performance

- First Contentful Paint: < 1s
- Bundle Size: < 50KB
- GPU-accelerated animations
- Zero external dependencies
