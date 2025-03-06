# The Angry Dummy (Tutorial Boss)

## Concept   
Arena with lot of space and a single wooden dummy at the other side. Player is teached gradually how to play the game and defeats the first boss with two phases.

Initial phases focuses on introducing each part of game one at a time. Going from movement, jumping, avoiding to range and melee combat. Finally it takes all elements and introduces decent challenge against a dummy, in slighthly crazy way.

## Introduction

The Giant Dummy drops on the opposing side of the arena.

## Keywords

TRAINING DUMMY, TUTORIAL, MOVEMENT, JUMPING, ATTACKING, AVOIDING, RUNNING

## Targeted Elements & Features
**Learning focus:** Goal is to teach player and avoid stressing or boring him to dead.  
**Simple layout:** Compared to later areas, this area is very simple and easy to navigate.  
**No rush:** Initial phase gives player all the time needed to succeed.   
**Phase-Based Restart:** Compared to all later bosses, this boss always respawns player in the phase, where player died.  

# Phases

### Description and Mechanics

Dummy has 2 different phases. Environment remains mostly same arena without any significant feature.
In first phase the features appear as player approaches the boss.
In second phase, each of the 3 dummies control arena in a certain way. Beating any, moves it's abilities to remaining dummies. The final dummy has all abilities and act's as biggest challenge as it inherits abilities from each dummy and it's own abilities are buffed.

### Tutorial / Hints
During the boss fights, player can see controls in left-center of the screens. (Small unobtrusive way.)
Additionally, important controls such as attacks and other are shown next to their indicators in bottom right panel.
Finally, the boss health bar has objective for current part written under it. Guiding player through this fight.  

### BOSS ROUGH DAMAGE TAKEN NUMBERS:
MINIMAL = 1%
MINOR = 2.5% - 5%
MAJOR = 10%
CRITICAL = 20%

## Phase 1 - Dummy

### Concept

The large dummy dominates the other side of the arena, as player tries to approach it various challenges appear, that block his path. 

### Challenges

Arena is split into 4 parts, each requiring player to learn aand master certain basics. Goal is to not explain, but guide player on right path. 

### Player Goal

Player has to reach dummy and defeat it.

### Failure

On defeat player is respawned at the start of the phase with popup that gives him hint how to beat this phase.
Mostly reads: Think about the objective and follow it.

### Layout
Player starts in a empty square arena with a dummy on opposite side.
![d1](https://github.com/user-attachments/assets/d85d68d1-bd6b-41a3-a285-f2bdd470f069)


### Parts 

As player starts moving 3 walls drop/appear splitting arena into 4 parts.

### 1. Parts - Movement
**Objective:** Move toward the Dummy  
**Description:** Straightforward, without any danger. As player approaches, 3 walls appear/drop/rise forcing him to follow strict path. 

### 2. Parts - Jumping
**Objective:** Reach Dummy, Use Jump  
**Main Area:** Path is blocked by several jumps. Safe jump on, Easy jump over, Combined jump on and over from higher place. Falling to spikes deal CRITICAL DAMAGE and teleport player at the start.  
**Question Mark:**  Current idea here: Large crates continuously drop down from the sky. Up to 3 crates can be stacked on self. Crates despawn overtime. Frequency TO BE DETERMINED, so it forces player to move and jump on them to reach end. Being hit by crates, destroys it and deal MAJOR DAMAGE to player. 
**End of area:** To reach next area player has to jump on small platform above spikes and from there to next area.

### 3. Parts - Avoidance
**Objective:** Reach Dummy, Avoid being hit, Pick & Throw
**First Area:** Rolling boulders move along the path, forcing player to navigate between them.
Boulders move in 3 variants as shown on layout, each layout gives player one path forward.  Amount of boulders depends on arena size and boulder size. Boulders drop into a pit and disappear. Boulders drop from the sky at the line. Boulders hitting player transports him to area before boulders. Player receives CRITICAL DAMAGE.  
**Secondary Area:** The path forward is blocked by rotating/whirlwinding dummy that continuosly pushes away a player, whenever is player looking at it. Dummy can't be reached to be hit with melee attack.   
Large piles of rocks is located in the corner, asking for player to pick rock from it and start throwing. Player needs to throw a rock at the dummy, when it temporarily stops rotating for 1 second.  

### 4. Parts - Combat / Attacking
**Objective:** Defeat Dummy   
**Health:** Dummy needs to be hit 8 times with melee attack. Ranged attack counts as half attack.  
**Mechanics:**  
1. Barrage  
**Description:** Dummy throws crates in fan shape toward the player. If we have crouch, than we can have low, spread in mid height, high barrages adding diversity to how is player forced to avoid. Otherwise, let them go close to ground and spread, so they can be either jumped over or avoided by positioning. Each crate is Small Crate.  
**Frequency:** Every 5 - 10 seconds launches single volley. Each 25%HP missing from the dummy, additional volley can be added. Or the Crates are exchanged for larger, that can't be destroyed by player attacks.   
**Small Crates:** On hit player receives MINOR DAMAGE, aim is to teach player to avoid being hit. Small crates drop pickable pebbles. Up to 10 pebbles can be on ground at any time. Despawn oldest. Small crates are destroyed on impact. Can be destroyed by any attack. Jumping on them can destroy them as well. Pebbles can be collected by running overthem or picking them.  
2. Great Slash  
**Description:** Dummy slashes the area before, dealing MAJOR DAMAGE if not avoided.  
**Frequency:** Every 5 - 10 seconds, does single slash. Each 25%HP missing from the dummy, the cooldown is reduced.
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
**Frequency:** Every 5 - 20 seconds, after being hit.    

**Phase Behavior:**  
Dummy starts with 1., 2. and 3. mechanic/attack. At 60%, 40% and 20% introduces additional mechanic in order 4,5,6. At 80% it introduces the whirlwind.
Attacks are used based on cooldowns. Finally, if player tries to stay for a longer time away from the dummy, it reduces cooldown from all ranges mechanics: 1. and 3. Thus player has to engage in melee.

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