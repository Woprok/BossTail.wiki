# The Angry Dummy (Tutorial Boss)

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