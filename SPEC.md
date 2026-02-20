# 贪吃蛇 Snake Game

## Project Overview
- **Project Name**: 贪吃蛇 (Snake)
- **Type**: Browser-based game (HTML/CSS/JS)
- **Core Functionality**: Classic snake game where player controls snake to eat food, grow longer, avoid hitting walls and self
- **Target Users**: Casual gamers

## Visual & Rendering Specification

### Scene Setup
- Single HTML canvas (600x400 pixels)
- Dark theme with neon-style aesthetics
- Grid-based movement (20x20 pixel cells)

### Visual Style
- **Background**: Dark gray (#1a1a2e)
- **Snake Head**: Bright green (#00ff88)
- **Snake Body**: Darker green gradient (#00cc66)
- **Food**: Red pulsing circle (#ff4757)
- **Grid**: Subtle grid lines (#2a2a3e)

### Effects
- Food pulse animation
- Score display with glow effect
- Game over screen with restart option

## Interaction Specification

### Controls
- **Arrow Keys**: Move snake (Up/Down/Left/Right)
- **Space**: Pause/Resume game
- **Enter**: Restart after game over

### Game Mechanics
- Snake starts at center with length 3
- Each food eaten: +10 points, snake grows by 1
- Speed increases slightly every 50 points
- Game ends when snake hits wall or self

## Acceptance Criteria
1. Snake moves smoothly on grid
2. Food spawns randomly on grid (not on snake)
3. Score updates in real-time
4. Game over triggers correctly
5. Restart works properly
