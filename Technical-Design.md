# GitHub Wiki: Technical Documentation

## Project Overview

**Project Type:** Cooperative 2D and 3D Game\
**Engine:** Unreal Engine 5.5.4\
**Target Platform:** Windows PC (Steam and local multiplayer)

This project is a cooperative game that features both 2D and 3D gameplay mechanics, set in a stylized garden environment. Players work together to solve puzzles and complete tasks using character-specific abilities.

---

## Project Structure

### 1. Folder Structure

```
/Content
  /Blueprints
    /Player
    /UI
    /GameLogic
  /Sprites
  /Meshes
  /Animations
  /UI
  /Audio
```

### 2. Main Components

- **PlayerController\_2D**: Controls for 2D character
- **PlayerController\_3D**: Controls for 3D character
- **GameMode\_Coop**: Handles game flow and rules
- **BP\_GameInstance**: Multiplayer session management

---

## Multiplayer Setup

### Network Type

- **Steam**: Integrated using Steam Online Subsystem
- **Local**: Supports LAN using UE5 default networking

### Blueprint Integration

- `BP_GameInstance`: Sets up and finds sessions
- `BP_PlayerController`: Spawns correct pawn based on player type (2D or 3D)

### Session Flow

1. Host creates session
2. Client joins via session search
3. GameMode sets appropriate character and map

---

## Gameplay Mechanics

### 2D Player

- Sprite-based character
- Platformer movement
- Can fit into narrow spaces and interact with small objects

### 3D Player

- Full 3D character controller
- Can move in all directions and manipulate 3D physics objects

### Cooperative Puzzles

- Require both players to complete
- Examples:
  - 2D player activates a lever to open a gate for 3D player
  - 3D player moves large objects to create a path for 2D player

---

## Technical Details

### Animation

- 2D: Flipbooks
- 3D: Skeleton animations using Animation Blueprints

### Input Handling

- Uses Enhanced Input system
- Separate mappings for 2D and 3D players

### Save System

- SaveGame Blueprint class
- Stores player progress and puzzle states

### Level Streaming

- Used for loading puzzle zones efficiently
- Triggers placed in level to manage transitions

---

## Troubleshooting

### Common Issues

- **Steam session not found**: Ensure Steam is running, and Online Subsystem is enabled.
- **Sprite not rendering**: Check camera setup and sprite orientation.
- **Network lag**: Minimize Tick usage and use RPCs wisely.

---

## Roadmap

-

---

## Contact

**Developer:** Bas Klaichid\
**Email:** basklaichid\@gmail.com

