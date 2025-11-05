# 3D Poison Glass Game

An interactive 3D game built with Three.js where players must choose between three wine glasses, one of which contains poison. This is a Russian Roulette-style game of chance with elegant visual presentation.

## 🎮 Game Overview

Three transparent wine glasses filled with colored liquids are presented to you. One glass randomly contains poison. Inspect the glasses, make your choice, and hope for the best!

## ✨ Features

### Visual Design
- **Elegant 3D Graphics**: Realistic wine glasses created with Three.js LatheGeometry
- **Transparent Glass Material**: See-through crystal glasses with realistic light transmission
- **Colored Liquids**: Three distinct liquids - Red Wine, Green Potion, and Blue Elixir
- **Atmospheric Lighting**: Dark mysterious background with dramatic colored accent lights
- **Smooth Animations**: Polished camera transitions and drinking animations

### Interactive Gameplay
- **Free Camera Rotation**: Click and drag to orbit around the glasses
- **Glass Inspection**: Double-click any glass to view the liquid from above
- **Audio Feedback**: Each glass plays a unique crystal-clear tone when inspected
- **Dramatic Outcome**: Intense animations reveal whether you survive or perish

### Game Mechanics
- **Random Poison Assignment**: Each round, one glass is randomly poisoned (33.3% chance each)
- **Fair Gameplay**: Truly random selection with no patterns
- **Instant Replay**: Quick restart to play again

## 🕹️ How to Play

1. **Explore the Scene**
   - Click and drag to rotate the camera around the glasses
   - View the three glasses from different angles

2. **Inspect the Liquids**
   - Double-click any glass to zoom in and view the liquid from above
   - Each glass will play a unique sound (low, mid, or high pitch)
   - Double-click again to return to the outside view

3. **Make Your Choice**
   - Single-click on a glass to drink from it
   - Watch the dramatic tilting animation
   - Hope you chose wisely!

4. **Outcome**
   - **☠️ YOU DIED!** - The glass contained poison (intense red message with shaking animation)
   - **✨ YOU ARE LUCKY!** - You survived! (vibrant green message with glowing effect)

5. **Play Again**
   - Click the "Play Again" button to start a new round
   - Each round has a new random poison assignment

## 🎯 Controls

| Action | Control |
|--------|---------|
| Rotate Camera | Click + Drag |
| Inspect Glass | Double-Click on Glass |
| Exit Inspection | Double-Click Anywhere |
| Drink from Glass | Single-Click on Glass |
| Restart Game | Click "Play Again" Button |

## 🎨 Visual Elements

### Three Glasses
- **Left Glass**: Red-pink liquid (warm, wine-like) - 350 Hz tone
- **Center Glass**: Bright green liquid (mystical, potion-like) - 550 Hz tone
- **Right Glass**: Deep blue liquid (mysterious, elixir-like) - 750 Hz tone

### Atmosphere
- Dark blue-purple gradient background
- Sophisticated lighting with soft shadows
- Colored accent lights matching each liquid
- Crystal-clear glass materials with realistic refraction

## 🚀 Getting Started

Simply open `index.html` in a modern web browser. No installation or build process required!

### Requirements
- Modern web browser with WebGL support (Chrome, Firefox, Safari, Edge)
- JavaScript enabled
- Web Audio API support

## 🛠️ Technical Details

### Technologies Used
- **Three.js (r128)**: 3D rendering engine
- **Web Audio API**: Dynamic sound generation
- **CSS3 Animations**: UI effects and transitions
- **Vanilla JavaScript**: Game logic and interactions

### Key Features Implementation
- **LatheGeometry**: Wine glasses created by rotating a 2D profile 360 degrees
- **Physical Materials**: Realistic glass rendering with transmission and transparency
- **Raycasting**: Precise mouse interaction detection
- **State Management**: Clean game state transitions (outside → inside → gameover)
- **Audio Synthesis**: Procedural crystal-clear tones using oscillators

## 🎲 Game Design

This game is a test of pure chance. While you can inspect all three glasses before making your decision, there are no hints or clues to reveal which glass contains poison. The colored liquids and unique sounds are for visual variety only - each round has an equal 1-in-3 chance for each glass to be poisoned.

## 📜 License

This project is open source and available for educational purposes.

## 🎮 Enjoy the Game!

Will you be lucky, or will you meet your doom? There's only one way to find out...

Choose wisely. 🍷
