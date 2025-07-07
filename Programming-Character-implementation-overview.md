# Character implementation overview

The player character implementation follows a modular and extensible architecture based on inheritance and environment-specific behavior.

At the core is the `PlayerBase` class, which encapsulates fundamental features such as input processing, movement, basic attacks, and core physics interactions. This class is designed to provide a stable foundation that is independent of specific game contexts.

Environment-specific subclasses like `Player.gd` and `TutorialPlayer.gd` extend and customize the player behavior according to the requirements of different gameplay scenarios. These subclasses contain the main gameplay loops that manage the player’s state, interactions, and responses within their particular context, such as handling damage differently or providing tutorial-specific guidance.

This design ensures that core player mechanics are centralized in the base class, while context-dependent logic remains isolated in specialized subclasses. 

## Scene Structure

The player character scene is based on a `CharacterBody3D` node. It includes:
- `Char_Mouseketeer_Rig`  
  The visual representation of the character.
- `AnimationTree`  
  Used for managing animation states and transitions.
- `CollisionShape3D`  
  Handles physical collisions of player with the environment and other objects.
- A few `Area3D` nodes (each with its own `CollisionShape3D`) are used for detection purposes:
  - Detecting overlaps with specific objects.
  - Examples include:
    - Pickup area – for detecting collectible projectiles.
    - Melee area – defines the space in front of the player where an enemy must be located to be hit by a melee attack.
    - Standing area – for determining the type of surface the player is currently on.

## Data
### PlayerDataModel.gd

`PlayerDataModel` is a resource-based data container for the player’s core attributes such as health, abilities (melee, ranged, dash), ammo, and other status values. It serves as a centralized place to manage player data separately from gameplay logic and emits signals on changes to enable UI or other systems to react accordingly.

### TutorialDataModel.gd

`TutorialDataModel` is a resource that stores data relevant for the tutorial gameplay flow, including:
- Current tutorial phase and phase range.
- Mappings between tutorial symbols and player input actions.
- Names, objectives for each tutorial phase.
- Control hint titles and detailed instructions for guiding the player through tutorial steps.    

This model centralizes tutorial content and mappings, allowing easy adjustment and localization without modifying game logic.

## Scripts overview
### PlayerBase.gd

Base class for the player character providing core functionality such as:
- Handles camera movement
- Processes movement input (walking, jumping, dashing)
- Manages attack input
- Implements aiming system
- Fires standard and special projectiles
- Handles pickup interactions via signals
- Manages animation states and transitions
- No level-specific or UI-related logic  

### Player.gd

Inherits from `PlayerBase` and extends it with level-specific gameplay logic, adapting behavior according to the game environment:

- Contains the main game loop that handles player behavior during gameplay   
- Manages interaction with enemies and environmental collisions  
- Handles damage with consequences like death or health reduction  
- Provides additional helper data and states relevant to in-level mechanics and player status  

### TutorialPlayer.gd

Inherits from `PlayerBase` and customizes behavior specifically for the tutorial context:

- Contains the main game loop tailored for tutorial gameplay   
- Damage handling is modified to allow respawning instead of death, facilitating player learning  
- Includes tutorial-specific states, events, and helper data to guide player progression and mechanics understanding  

## Game Loop
In the player’s game loop (`_physics_process(delta)`), the appropriate functions from the parent class are called.
It performs the following tasks in order:
- Camera Handling
- Process input
- Attack handling
- Animation updates
- Movement

## Damage handling
The `TutorialPlayer` cannot be killed. Instead of dying, when damage is received, the player triggers a respawn action that returns them to a predefined respawn point within the tutorial scene. This allows the player to learn mechanics without penalty or permanent death.

The `Player`'s death ends the game.

## Communication and Interaction
### Input Handling
The player script processes input events (keyboard) to control movement, jumping, dashing, and attacking. These inputs drive the internal state machine and animations.
### Signals
The player emits signals to notify other systems of important state changes such as
- `OnHealthChanged`: Emitted whenever the player’s health value changes. Used to update health UI elements.
- `OnAmmoChanged`: Emitted when the player’s ammo status changes. 
### Collision and Area Detection:
The player uses CollisionShape3D and multiple Area3D nodes to detect interactions with the environment, pickups, and enemies. For example, the melee attack hits enemies within the melee Area3D.
### Direct Node References:
Certain gameplay elements are referenced directly in code to enable interactions.
### Autoloaded singleton scripts:
The player scene interacts with autoloaded singleton scripts to trigger global game events like `PlayerDefeated()` or `PlayerVictorious()`.