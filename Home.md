# Dreary Dungeons Wiki

Welcome to the official *Dreary Dungeons* wiki! This wiki serves as a guide for players, contributors, and developers.

## Table of Contents
1. [Introduction](#introduction)
2. [Installation Guide](#installation-guide)
3. [Gameplay Mechanics](#gameplay-mechanics)
4. [Enemy & Boss Guide](#enemy--boss-guide)
5. [Level & Dungeon Design](#level--dungeon-design)
6. [Development & Modding Guide](#development--modding-guide)
7. [Sound & Visuals](#sound--visuals)
8. [FAQs & Troubleshooting](#faqs--troubleshooting)

## Introduction
*Dreary Dungeons* is a fast-paced dungeon crawler built with Pygame. Players battle their way through dark, procedurally generated dungeons, using ranged attacks and bombs to fight enemies. The game features dynamic lighting, a variety of enemies, and challenging boss fights.

## Installation Guide
To install and play *Dreary Dungeons*, follow these steps:

1. **Clone the repository:**
   ```sh
   git clone https://github.com/yourusername/dreary-dungeons.git
   ```
2. **Navigate to the project folder:**
   ```sh
   cd dreary-dungeons
   ```
3. **Install dependencies:**
   ```sh
   pip install pygame perlin-noise
   ```
4. **Run the game:**
   ```sh
   python Dreary_Dungeon.py
   ```

## Gameplay Mechanics
- **Movement:** `W` to jump, `A/D` to move left/right.
- **Combat:** Left-click to shoot, right-click to throw bombs.
- **Kill Goals & Portals:** Defeat a set number of enemies to unlock the portal to the next dungeon.
- **Health Management:** Avoid enemy attacks and use health pickups to survive.

## Enemy & Boss Guide
- **Common Enemies:** Worms, Skeletons, Green Bats, Lava Crabs.
- **Boss Fights:** Each major level features a unique boss with powerful attacks.
- **Enemy Behavior:** Some enemies shoot projectiles, others charge at the player.

## Level & Dungeon Design
- Procedurally generated dungeons with randomized enemy spawns.
- Different biomes: grasslands, dungeon interiors, lava caves, and corrupted zones.
- Traps, environmental hazards, and obstacles.

## Development & Modding Guide
- **Game Structure:** Overview of main scripts (`Dreary_Dungeon.py`, `player.py`, `enemy.py`, etc.).
- **Adding New Enemies:** Modify `enemy.py` to introduce new creatures.
- **Custom Levels:** Edit the `assets/map/map.json` file.

## Sound & Visuals
- Background music and sound effects enhance immersion.
- Lighting system using special effects for depth.
- Particle effects for explosions and gunfire.

## FAQs & Troubleshooting
**Q: The game won’t launch. What do I do?**
A: Make sure you have Python and Pygame installed.

**Q: How do I save progress?**
A: Currently, the game does not support saving; each session is a fresh start.

**Q: Can I play with a controller?**
A: Not yet, but controller support is planned for future updates.

---
For more help, report issues on the GitHub repository!

