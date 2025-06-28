# Combat System
The game uses a percentage-based health and damage model to simplify health handling and make damage sources more modular. The system supports `non-lethal hits`, `multi-phase bosses`, and `environmental damage`.

## Health System Overview
### General
- All characters (player, enemies, bosses) and objects use a health system based on percentage of Max HP.
- Maximum percentage can be over 100%, but for current version we always use 0% - 100% range.
- For certain enemies and objects we might utilize hits to destroy system. In most cases, this will be just setting damage cap per attack instance.
- Damage and healing are expressed as percentages.
- Healing and damage can be based on:
   - Max HP (e.g. heal 100% of max HP)
   - Remaining HP (e.g. heal 30% of current HP)
   - Flat % HP (e.g., damage is 20% of the HP, which in fact is 20% of Max HP). This is common as we are almost always using 0% - 100% range.
- Damage sources can be marked as nonlethal, preventing them from reducing HP below 1%.

### Player Character
- Starts with 100% HP.
- Can take damage from:
   - Enemy attacks (melee/ranged/contact)
   - Environmental hazards (e.g. spikes, boulders)
- Can be healed by pickups or scripted events.
- Supports both max-based and current-based healing and damage.

### Enemies
- Each enemy has configurable % HP (does not need to be 100%).
- Typically killed in one or two hits unless specified otherwise.
- Enemy behavior is triggered by player proximity, damage taken, or phase logic.

### Boss
- Bosses can have more than 100% HP to allow for multi-bar health pools.
- Each boss has multiple hit targets (e.g., core, limbs), each with a damage modifier:
   - Example: body = 100%, arm = 50%, submerged head = 0%


## Player Attacks
- Player attacks deal damage expressed in percentages of target HP.

### Melee (Stab)
- The player performs a frontal swipe or stab.
- Range and arc are defined by the equipped weapon.
- Can hit multiple targets in front of the player.

### Ranged (Throw)
- The player throws a projectile (e.g., pebble).
- The trajectory is shown via a visual arc indicator during aiming.
- Arc shape and speed are configurable per projectile type.
- Can be limited by ammo (tracked visually in HUD).

### Defense
- Player can block projectiles by well-timed melee and ranged attack

## Combat Flow

### Phase Transitions
- Boss fights are divided into phases. 
- Each phase ends when a specific trigger condition is triggered, e.g. current health is fully depleted 

### Fight End States
- Victory: Boss HP reaches zero, triggering VictoryScreen. Progress to next level.
- Defeat: Player HP reaches zero, triggering DefeatScreen. Player can restart.
- Phase Transition: Boss HP reaches a defined % threshold or state event triggers. Moves to next combat pattern.
- Phase Level Transition: Boss HP reaches a defined % threshold or state event triggers. Moves to next level that contains different phase.

### Environment Hazards
- Static or dynamic elements in the level that can damage the player or enemies: boulders, spikes
- Most of the hazards are either objects or areas that inflict damage.
- Deal fixed % damage
- Player and enemies can trigger create / trigger hazards
- Player can lure enemies into hazards 

### Player Respawn
- In situations where player drops out of the arena, e.g. falls to water. Player is respawned and takes damage.
   - Player can't take action immediately after this, small cooldown ~0.5 sec

### Knockback
- Attacks can knockback player or force him to be moved to specific position (e.g., thrown)
