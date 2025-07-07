# Architecture Overview
This document provides an overview of the project’s architecture, its core systems, and how components interact. It is a 3D game developed in Godot Engine 4 using GDScript. The project follows a modular, event-driven architecture built on Godot’s scene system. Gameplay elements such as the player character, boss enemy, minions, levels and UI are implemented as separate reusable scenes and scripts.

## Project Structure
### [Assets](https://github.com/Woprok/BossTail/tree/master/assets)
Contains multimedia files used in the game, such as images, textures, animations, sounds and music.
These files provide the visual and audio elements of the game.
### [Data resources](https://github.com/Woprok/BossTail/tree/master/data_resources)
Stores all the data, configurations and models which are not part of the core game logic but define parameters and settings used throughout the game.
### [Scenes](https://github.com/Woprok/BossTail/tree/master/scenes)
Contains Godot scene files (`.tscn`) that make up different parts of the game. This includes game levels, tutorial scenes and other gameplay areas.
### [Scripts](https://github.com/Woprok/BossTail/tree/master/scripts)
Contains all game logic written in GDScript, managing player behavior, enemies and game mechanics.
### [User interface](https://github.com/Woprok/BossTail/tree/master/user_interface)
Contains game screens and logic for managing UI elements and switching between different interfaces.

## Core Components
* [TutorialPlayer.gd](https://github.com/Woprok/BossTail/blob/master/scripts/TutorialPlayer.gd), [Player.gd](https://github.com/Woprok/BossTail/blob/master/scripts/Player.gd)
Handles player movement, jumping, dashing, and interactions with the environment. Communicates via signals and events.
* [ToadBoss script](https://github.com/Woprok/BossTail/blob/master/scripts/Frog.gd)
Implements enemy behavior with specific attack patterns and AI logic. Active within level scenes.
* [UI Manager script](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.gd)
Controls which screen is currently active and handles transitions between them.
* [Game Instance script](https://github.com/Woprok/BossTail/blob/master/GameInstance.gd)
Manages switching UI, pausing and unpausing, etc.

## Game Flow

Scene transitions (e.g. from tutorial to level 1) are handled by the `GameInstance` and `UIManager` scripts. Each level scene is responsible for executing its own internal gameplay loop. Core gameplay occurs through interaction between the player, enemies (such as the boss or flying minions), and environmental gameplay mechanic like the `WaterBubble`. Combat mechanics are implemented in both the player and enemy scripts, including damage handling, attacks.

## Communication Between Components

The project uses an **event-driven communication model** based on Godot's signal system and direct references between scene nodes. Components communicate in the following ways:

### Signals
- Signals are widely used for decoupling logic.  
- For example, the player emits signals when health changes, which are received by UI components such as the health bar.

### Node Paths and Scene Hierarchy
- Some nodes are connected via fixed node paths or dynamically assigned references.  
- For example, the `Player` node is referenced by level scripts to track its state or position.

### Autoloaded Singletons
- Global scripts like [`GameInstance.gd`](https://github.com/Woprok/BossTail/blob/master/GameInstance.gd,[`AudioClipManager.gd`](https://github.com/Woprok/BossTail/blob/master/scripts/AudioClipManager.gd)) are autoloaded and accessible anywhere in the project.  

### UI and Gameplay Separation
- The UI is kept modular and communicates with gameplay scenes through signals and manager scripts  
  (e.g. [`UIManager.gd`](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.gd)).  
- This separation allows UI components to react to game state changes without direct dependencies.

### Level-Specific Interactions
- Each level manages its own scene-specific logic (e.g. environment hazards, win conditions).  
- Levels emit signals when completed to trigger transitions via the `GameInstance`.

This communication architecture allows for modularity, reusability, and a clear separation of responsibilities between components.

## Game scenes
### [Tutorial Scene](https://github.com/Woprok/BossTail/blob/master/scenes/TutorialScene.tscn)
Provides interactive guidance for new players by explaining core gameplay mechanics. The scene displays contextual UI hints based on the player's position within the scene. After completing the tutorial, Level 1 is automatically loaded.
### [Level 1 Scene](https://github.com/Woprok/BossTail/blob/master/scenes/FirstPhase.tscn)
The first full gameplay level that introduces core mechanics such as movement, combat, and enemy behavior. Players face initial challenges and encounter the boss’s basic attack patterns.
### [Level 2 Scene](https://github.com/Woprok/BossTail/blob/master/scenes/SecondPhase.tscn)
A more challenging level featuring additional enemy minions, environmental hazards such as water bubbles and spikes, and an enhanced boss with more complex attack patterns.
### [Mouseketeer Scene](https://github.com/Woprok/BossTail/blob/master/scenes/characters/Mouseketeer.tscn)
This scene represents the player character "Mouseketeer." It includes movement, jumping, dashing, and interaction mechanics. It handles player input and communicates with other systems via signals.
### [ToadBoss Scene](https://github.com/Woprok/BossTail/blob/master/scenes/characters/ToadBoss.tscn)
This scene contains the boss enemy "ToadBoss." It implements specific attack patterns and health management.
### [Fly Scene](https://github.com/Woprok/BossTail/blob/master/scenes/Fly.tscn)
This scene represents a minion called "Fly" with multiple states defined by the `FlyState enum`. The Fly is part of the swarm and damages the player’s health.
### [TutorialDummy Scene](https://github.com/Woprok/BossTail/blob/master/scenes/TutorialDummy.tscn) and [TutorialMiniDummy Scene](https://github.com/Woprok/BossTail/blob/master/scenes/TutorialMiniDummy.tscn)
These scenes represent tutorial enemies that appear in the tutorial level. They have specific behaviors designed to teach the player the correct game mechanics.
### Game object scenes
Objects like `StonePlatform`, `Lily`, `Boulder`, `Crates`, `Spike`, `PebbleProjectile`, etc. are used to build the environment and interact with the player, including dealing damage to the boss or the player.