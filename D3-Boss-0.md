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

## Phase 2 - Basic Combat

### Transition

The dummy moves by rotating toward the player and player is now stuck in the triangle area as shown on layout above.

### Concept

Player faces the awakened dummy in the combat. Dummy is still and inanimate object that occasionally makes an attack. Player needs to beat the dummy to finish the tutorial.

### Challenges
Learning basic attack pattern and avoiding attacks. Using melee and ranged attacks against an enemy.

### Player Goal
Avoid attacks and hit the dummy to drain all its health.
**Objective:** Defeat Dummy   
**Health:** Dummy needs to be hit 8 times with melee attack. Ranged attack counts as half attack.  

### Failure
On defeat player is respawned before the dummy and dummy has full health again. (Restart from beginning of the phase)

### Layout
Enclosed triangular area with the dummy. Walls are filled with spikes.

**Mechanics:**  
1. Barrage  
**Description:** Dummy throws crates in fan shape toward the player. If we have crouch, than we can have low, spread in mid height, high barrages adding diversity to how is player forced to avoid. Otherwise, let them go close to ground and spread, so they can be either jumped over or avoided by positioning. Each crate is Small Crate.  
**Frequency:** Every 5[MIN=CD REDUCED] - 10[MAX=STARTING VALUE] seconds launches single volley. Each 25%HP missing from the dummy, additional volley can be added. Or the Crates are exchanged for larger, that can't be destroyed by player attacks.   
**Small Crates:** On hit player receives MINOR DAMAGE, aim is to teach player to avoid being hit. Small crates drop pickable pebbles. Up to 10 pebbles can be on ground at any time. Despawn oldest. Small crates are destroyed on impact. Can be destroyed by any attack. Jumping on them can destroy them as well. Pebbles can be collected by running overthem or picking them.  
2. Great Slash  
**Description:** Dummy slashes the area before, dealing MAJOR DAMAGE if not avoided.  
**Frequency:** Every 2[MIN=CD REDUCED] - 10[MAX=STARTING VALUE] seconds, does single slash. Each 25%HP missing from the dummy, the cooldown is reduced.
3. Whirlwind  
**Description:** Dummy spawns box under self rotates and pushes everything away.    
**Duration:** 3[MIN=CD REDUCED] - 9[MAX=STARTING VALUE] second. At the end smashes player to the wall.
**Frequency:** Every times dummy takes 10% of damage. Can be interrupted by destroying the box. 
**Danger:** Indirect from hitting the walls, if it's not interrupted.

**Phase Behavior**  
Dummy starts will all 3 moves. Each 5% of lost health cooldowns on all abilities are reduced. Barrage & Great Slash & Whirlwind -0.5s
All 3 attacks are used as described above. Thus 1. & 2. are used on cooldown. 3. is triggered by taking damage.