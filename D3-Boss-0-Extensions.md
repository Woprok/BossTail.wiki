# Unique Phase
This extension describes additional phase / replacement for basic phase 2 for tutorial to showcase more possibilities early.

## Phase 2 - Angry Dummy

### Transition

The dummy is defeated and explodes into three dummies that drop in remaining 3 corners.

### Concept

Player faces the 3 dummies, each with unique behavior. As player progresses the dummy merges back into single one, until it's defeated. With each dummy the abilities of the remaining dummies are strengthened. Player can define his own challenge, by defeating dummies in specific order. Player defines, which ability will be the most powered up.

### Challenges

Player has to combine all elements learned from the previous phase and apply them in continuity. At the same time he is provided a decision to choose what is best approach of defeating dummies.

### Player Goal

Player has to defeat 3 dummies and survive.  
**Objective:** Defeat dummy. Choose wisely. 

### Failure

On defeat player is respawned at the start of the phase with popup that gives him hint about the boss behavior.

### Layout
Player starts at the place, where dummy was located in last phase. All elements from previous phase disappear.
![d2](https://github.com/user-attachments/assets/6cdab490-98d5-4128-b01b-1872cfb4ce79)
RED and GREEN are closer to player, BLUE is on opposite side of player.

### Mechanics
3. Flying Sword  
**Description:** Dummy throws a sword at players position. Sword rotates for some time on area, dealing continuos damage. Each second standing in the area player takes MINIMAL damage.     
**Frequency:** Every 5 - 10 seconds, throws single sword. Each 25%HP missing from the dummy, additional sword is thrown. Duration is extended.  
4. Mount on Rolling Boulder (Maybe only for 2nd phase)  
**Description:** Boulder drops before the dummy and dummy jumps on a boulders. Moving several times in random direction, stopping only on hitting wall. Being hit by dummy deals CRITICAL DAMAGE.     
**Frequency:** Every 10 - 20 seconds. Each 25%HP missing from the dummy, the cooldown is reduced.  
5. Exploding Jumping  
**Description:** Dummy summons several crates and jumps on them. Each time dummy lands on crate it explodes and pushes player toward the wall. Player takes MAJOR DAMAGE. Player has enough time to destroy the crate with melee attack. Dummy is immune to damage during this attack (Glows).    
**Frequency:** Every 10 - 20 seconds. Each 25%HP missing from the dummy, the cooldown is reduced and amount of creates increased.   
6. Illusions   
**Description:** Dummy summons several copies. Randomly exchanging position with one of them. Player has to find the real one. All copies use same skills as the main dummy until discovered.      
**Frequency:** Every 10 - 20 seconds from the last time it was discovered. Each 25%HP missing from the dummy, the cooldown is reduced.    
7. Whirlwind  
**Description:** Dummy rotates and pushes everything away, including other dummies. Dummy jumps upward and lands on freshly summoned small crate. On interrupt, dummy is stunned for 5 - 15 seconds.    
**Frequency:** Every 10-20 seconds, after being hit.    

### 2nd Phase Behavior Changes 
Following changes should be applied to Phase 2 described in the default document.   

This assumes 1. is Barrage, 2. is Great Slash.  
Whirlwind is Extra. and does not count as attack.  

Dummy starts with 1., 2. and 3. mechanic/attack. At 60%, 40% and 20% introduces additional mechanic in order 4,5,6. At 80% it introduces the whirlwind.
Attacks are used based on cooldowns. Finally, if player tries to stay for a longer time away from the dummy, it reduces cooldown from all ranges mechanics: 1. and 3. Thus player has to engage in melee.

### Phase Behavior
Each dummy has different color of decorations on them: RED, GREEN, BLUE.  
Each dummy has two of 6 mechanics. Each cooldown is altered, to be much more frequent.   
RED dummy uses Flying Sword and Exploding Jump.  
BLUE dummy uses Barrage and Illusions.  
GREEN dummy uses Great Slash and Mount and Rolling Boulder.  

Each behave as a single dummy in phase before.   

GREEN dummy is always chasing player as Mount and Rolling Boulder has no cooldown, if player is outside of the reach.  
BLUE dummy actively avoids player as much as possible.   
RED dummy switches between chase and avoid mode (chase->avoid->chase->avoid).  

After a dummy is defeated, remaining dummies receive basic version of the defeated dummy attacks. Dummies original abilities receive additional boost on top of any boost received from damage. 

All dummies have whirlwind. Only one dummy can use whirlwind at a time. As long as at least 2 are alive, whirlwind dummy can't be interrupted, but the strength of push is weaker and duration is shorter.  


**Notes:**  
5. and 6. require reasonable spawn point decision mechanic. Simplest solution would be throw them on random point on circle that has center on old position of the dummy. The same circle could be casted from player and that would serve as all possible spawn points. The idea behind both is for player to be forced to pursue spawned objects. So we want them in reasonable distance from player. Distance is dependent on arena size.