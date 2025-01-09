TODO rethink this or just expect % to be above 100%
# Damage System & Health System
- we will utilize % based HP system, primarily due to lack of mechanics that would utilize normal values
## Player Character
- player has 100% HP (default)
- it can take damage from enemy attacks or environment, or from colliding with enemies
- it can take 0-100% damage from max HP
- it can take 0-100% damage from remaining HP
- it can be healed by 0-100% from max HP
- it can be healed by 0-100% from remaining HP
- both options for taking damage can have flag **nonlethal**

## Enemies
- enemies have configurable % HP
## Boss
- bosses can have % HP above 100% (I am leaving this here, so we can have bosses with multiple HP bars)
- boss has multiple hit target areas, each hit target area has % amount of damage it takes from attack sources
## Player Character
## Enemies
## Boss

# Player Attacks
- attacks deal % amount of the damage
## Melee
- player swings from front one side to another
- range is defined by weapon
## Ranged
- player throws object from hand in arc to position (make the arc configurable for different throw-able objects, knife, rock)
- shows expected trajectory during the aim
# Enemy Attacks
# Environment Hazards
- object that deals damage to player
