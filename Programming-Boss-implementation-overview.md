# Boss Implementation Overview

The boss character is implemented as a modular and extensible system designed to support multiple attack patterns and phase transitions.

## Scene Structure

The boss scene is based on a `CharacterBody3D` node. It includes:

- **Char_ToadBoss**  
  The visual representation of the character.
- **AnimationTree**  
  Used for managing animation states and transitions.
- Multiple `CollisionShape3D` instances for different parts of the toad boss's body,  
  handling physical collisions with the player, environment, and other objects.
- A few `Area3D` nodes (each with its own `CollisionShape3D`) used for detection purposes:  
  - Detecting overlaps with specific objects.  
  - Examples include:  
    - Tongue area – detects tongue collisions with the player.  
    - Body area – collision area for swimming damage.  
    - Ground area – determines the type of surface the boss is currently on.

## Data

### BossDataModel Overview

`BossDataModel` is a `Resource` class used to store the boss’s health and basic attributes.

## Scripts Overview

- **[Frog.gd](https://github.com/Woprok/BossTail/blob/master/scripts/Frog.gd)**  
  Implements boss behavior.  
  Handles animations, health changes, and collision detection.  
  Manages attacks, damage, and death.

## Game Loop

In `_physics_process(delta)`, the boss performs the following:

- Follows a predefined path.  
- Executes different logic depending on the level (Level 1 or Level 2) due to differing mechanics.

### Level 1

- Handles movement based on the current subphase:  
  - Ground movement (jumping, attacking).  
  - Water movement (swimming, bubble attack).  
- Attack handling:  
  - Each attack has its own cooldown and triggering conditions, such as the boss’s health or the player’s position.  
  - When the conditions are met and the cooldown has expired, the corresponding attack is executed.

### Level 2

- Consists of a single phase focused on jumping and attacks.  
- Eating ability added, with its own cooldown.  
- Attack handling:  
  - Each attack has its own cooldown and triggering conditions, such as the boss’s health or the player’s position.  
  - When the conditions are met and the cooldown has expired, the attack is executed.

## Damage Handling

- Receives damage from collisions or signals.  
- Decreases health accordingly.  
- Different damage values for different body parts and phases.  
- Triggers death sequence when health reaches zero.

## Communication and Interaction

### Signals

- `OnHealthChanged:` Emitted whenever the boss’s health value changes. Used to update health UI elements.

### Collision and Area Detection

- The boss uses `CollisionShape3D` and multiple `Area3D` nodes to detect interactions with the player and environment.

### Direct Node References

- Certain gameplay elements are referenced directly in code to enable interactions.

### Autoloaded Singletons

- Interacts with autoloaded singletons for global game events (e.g., level completion).