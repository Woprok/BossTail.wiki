# The Abyssal Croaker
### Concept
A massive frog dominates a swamp. Player has to navigate unstable terrain and vanquish the frog from the swamp. 
As the battle progresses frog becomes more and more active and with her the terrain changes from peaceful swamp to volcanic nightmare.

Player is required to navigate the terrain and various attacks to survive and defeat the frog in melee combat.
Frog threatens player by spitting, powerful tongue attacks and by creating various environmental dangers.

### Introduction
The Giant Frog slumbers in middle of the serene swamp with floating lily pads, occasionally eating the fly flying around. The swamp is dominated by few large stone platforms.

### Keywords
FROG, FLY, FEEDING, PLATFORMS, SWAMP, WATER, SWIMMING, BUBBLES, LAVA 

### Targeted Elements & Features
**Platforming focus:** Each phase forces the player to adapt and react to ever changing platforming challenges.  
**Environmental progression:** The setting escalates from a swamp to a boiling lake, then a volcanic battlefield.  
**Strategic fly mechanics:** Flies, give player limited controll over Frog.  
**Persistent attacks:** Each phase adds new attacks or twists, while retaining previous ones.  

# Phases
### Description and Mechanics
Frog has 3 different phases. Each with unique environment changes and twists and challenges.   
Frog has a healthbar unique for each phase.
Each phase ends when the Frog healthbar is fully depleted.

**BOSS ROUGH DAMAGE TAKEN NUMBERS:**  
MINIMAL = 1%  
MINOR = 2.5% - 5%  
MAJOR = 10%  
CRITICAL = 20%  

HEAVY DAMAGE = TRIGGERS SUB-PHASE TRANSITION

## Phase 1 – Awakening of the Slumbering Giant
### Concept
Frog is mostly lazily rests and ignores the player. As player pokes more and more into the frog, it becomes more aggressive, but mostly sluggish. By the end of the phase it's active and tries to actively retaliate against the player.

### Challenges
Player is slowly introduced to core frog mechanics: Spitting, Tongue, Swimming, Jumping.
Player is forced to learn to navigate the swamp and distinguish between the two types of platforms and their quirks.
Player has to avoid falling into the water. Wet Mouse is dead Mouse.

**Note:** Swimming for player is not going to happen, at best we could consider water-surface running.

### Player Goals
Player needs to reach the frog and deal massive damage to it multiple times to end this phase.
Player needs to avoid slowly increasting frequency of Frog attacks.

### Environment
**Stone Platforms** - Large rocky platforms sitting comfortably above the water.   
**Lily Pads** - Smaller platforms floating on the water. After player lands on them, they start sinking into the water, forcing player to move away from them. Lily Pads slowly recover, once player leaves them. Lily Pads can take damage from any source, this makes them to fully sink. Recovering much slower than usual.

**Note:** We can't destroy Lily Pads as that would hardlock player from being able to reach other platforms. 

### Environment Objects
**Pebbles** - Small stones that are spawned and respawned on the platforms. Player can pick up and throw them.  
**Boulders** - Large stone that appears on the platform when frog lands on it. 1 - 2 boulders appear, when frog lands on a platform. If they are present on a platform, when frog jumps on it, they are launched away. Boulders sink the Lily Pads platforms. If they drop on the Frog, while Frog is swimming, they deal massive damage to Frog.

### Layout
![image](https://github.com/user-attachments/assets/40a20347-ea19-4111-ad09-d221aac6a4cd)

### Phase Behavior
Frog switches between 2 sub-phases. In each subphase it has different behavior.
Each time frog takes massive damage, it switches to the other subphase.

### Sub-Phase - Grounded
**Description:** Frog sits on one of the platforms, facing the player and defending against his attacks.  
**End Conditions:** This phase lasts until frog is heavily damaged. Takes HEAVY DAMAGE from start of this subphase. 
**Boss Mechanics:**  
1. **Spit Attack**  
**Description:** Frog spits sticky aciding liquid on player.    
**Requirements:** Frog was hit at least once.  
**Effect:** On hit player take damage. On hit objects are destroyed, lily pads are sinked and recover very slowly. Area where the spit landed creates a sticky puddle that slows movement and prevents jumping.  
**Frequency:** Approximately every ~5 seconds another attack is launched toward the player. Only if player is on different platform than the frog.    
**Projectile Speed:** Projectile requires instant movement of the player to avoid being hit.  
2. **Tongue Swipe & Push Attack**  
**Description:** Frog swipes with the long tongue, pushing and damaging player or objects.   
**Requirements:** Frog was reduced to half hitpoints.  
**Effect:** On hit player takes damage and is launched into the air. On hit objects take damage and are launched into air, if they survived. Can't affect Lily Pads.  
**Frequency:** Approximately every ~10 seconds after previous tongue swipe, if player is not on the frogs current stone platform, but within the reach. If player is on the same platform this attack is only one that frog does, every ~2-4 seconds.    
3. **Tongue Grab & Throw Attack**  
**Description:** Frog launches the long tongue toward the player, grabbing and throwing player away.    
**Requirements:** Frog was reduced to one quarter of hitpoints.  
**Effect:** On hit player takes damage and is thrown on another platform, that is farthest away from the frog. If the frog is in middle, throw player randomly to platform on left or right.  Objects are not affected by this attack.  
**On miss:** The tongue remains extended for small period of time. Allowing player to damage the frog.  
**Frequency:** Approximately every ~10 seconds after previous tongue grab, whenver player is within the Frog reach.

**Boss Damage Taken:**
- Legs take MINOR DAMAGE, requires multiple hits to cause HEAVY DAMAGE.  
- Head takes MAJOR DAMAGE, requires single hit to cause HEAVY DAMAGE.  
- Tongue requires at least 3 to cause MINOR DAMAGE, or at least 5 to cause MAJOR DAMAGE to the frog. Does not trigger HEAVY DAMAGE. Instead Frog is stunned for few seconds ~5 seconds, taking additional damage from next hit. 

**Boss Behavior:**
Frog is mostly reacting to player.
Once HEAVY DAMAGE is triggered, the frog selects one of the three adjecent platforms and jumps to it. Immediately after landing jumps to the water. Triggering transition to the other sub-phase.

### Sub-Phase - Swimming
**Description:** Frog swims around the last two platforms it visited. Ideally in 8 shape.  
**End Conditions:** Either the frog get's tired of swimming or player forced it out of the water by dealing HEAVY DAMAGE.  
**Duration:** Approximately 4 laps (ideally 30 seconds of swimming) around the platforms.    
**Boss Mechanics:**   
1. **Bubble** 
**Description:** Frog opens mouth and launches bubble aim at the player. On contact player is send flying.      
**Requirements:** Always available.  
**Effect:**  On contact with player or any object the bubble explodes. Dealing damage to surrounding objects and player. Incluing launching them into air or pushing them slightly back.   
**Frequency:** Approximately every ~4 seconds another attack is launched toward the player. 

**Player Mechanics:**
1. **Throw Pebble**
**Description:** Player can throw small pebbles collected from the ground.

2. **Push Boulder** 
**Description:** Player can push boulder by running into it or hitting it. Boulder can be dropped on the Frog.

**Boss Damage Taken:**
Frog takes MINIMAL damage from the pebbles on hit.
Frog takes CRITICAL damage from the boulders being dropped on it. This counts as HEAVY DAMAGE.

**Boss Behavior:**
Frog swims in 8 shape around the last 2 platforms visited. Occasionally stopping to launch bubble. In process exposes head to be hit by pebbles. Frog swims very close to platforms, so the boulders can be dropped on it.  

On HEAVY DAMAGE frog switches to the Grounded sub-phase. Thus it selects closest unoccupied stone platform and jumps on it.

## Phase 2 – The Boiling Swamp
### Transition
Frog jumps into middle platform and smashes it, breaking it into multiple pieces. Landing on a new large lily pad with flowers. Player is forced on one of the 4 remaining platforms, if he was located in the middle.

**Note:** Consider removing the middle platform from being targetable for frog, once it reaches 26% of HP in previous phase, so we don't have to deal with that at all, if we try to have seamless transition between phases.

### Concept 
The once-tranquil pond begins to boil, with bursts of superheated bubbles starts rising to the surface.  
Water level is lowered, adding vertical challenges as stone platforms, broken stone platforms and lilies are now in different heights. Finally, Flys are now flying around the center.  

### Challenges
Frog is now in full aggression mode and actively tries to defeat player.  
Player is introduced to vertical challenges as jumping now requires to account for difference in height of the platforms and lilies.  

### Player Goals
Player needs to continue fighting the frog, that is more aggressive. Additionally, new challenge in forms of flys is introduced.

### Environment
**Stone Platform** - Same as in previous phase.  
**Stone Platform Shards** - Smaller stone platforms appearing around the middle. Each have multiple spikes around it.
**Lily Pads** - Now comes in two different forms, one with spikes and one with flowers. Flower lilies have Flys flying around. Spike lilies have few spikes from different angles, forcing player to be careful, choosing from which direction to land on them.    
**Large Lily Pad** - Large lily in the middle, surrounded by aggresive swarm of Flys that hunts player down, if he approaches any of the stone platform shards or the large lily.  
**Superheated Bubbles** - Occasionally, group of bubbles emerges from the water. The frequency is tied to Frog HP. The less HP, more bubbles appear. Mechanically, they are same as Frog Bubble attack, only they are not targeting player, instead they surround the platform, player is currently at.  

### Layout
![image](https://github.com/user-attachments/assets/b1c50986-d296-42c6-8896-a7625f695bd9)
### Phase Behavior
Frog is continuously attacking player and running away from him. Similiarly to the behavior of Sub-Phase 1 - Grounded.  

**End Conditions:** Frog healthbar is fully deplted.  
**Mechanics:**  
1. Ground Slam  
**Description:** Frog slightly jumps to the air and slams on the platform.  
**Requirements:** Always available if Frog is standing on a stone platform.  
**Effects:** Each slam deals damage to all objects and player located on it. Additionaly, pernamently damages the platform. After being slammed 2 times, platform is destroyed. Destroyed platforms is split into multiple disjointed shards. When platform is destroyed player is launched into the air and frog immediately jumps to next stone platform.  
If all stone platforms are destroyed, frog pernamently moves to middle lily pad platform.     
**Frequency:** Every 5 - 10 seconds, if player is on same platform as the frog.
2. Swarm of Flys  
**Description:** Swarm of flys chases the player around.  
**Requirements:** Player is located in the middle lily or surrounding stone shards.   
**Effects:** Slowly drains player HP, if it reaches him.    
**Frequency:** Always chases the player, if he is located in the area.  
**Counter-Measures:** Swarm can be temporarily dispersed, if it's hit by one of the frog attacks or player throws 2-4 pebbles into it. Dispersed swarm regroups in 30 seconds.
4. Spit Attack  
**Changes:** None  
4. Tongue Swipe & Push Attack  
**Changes:** None  
5. Tongue Grab & Throw   
**Changes:** Comapred to Phase 1, in Phase 2 exclusively targets flys. Throw can happen, if a player is grabbed. If stone platforms are destroyed, throwing part is no logner eligible.  
Finally, this attack can cause instant CRITICAL damage, if tongue hits spike.  
See next part Feeding Time.
6. Feeding Time  
**Description:** This describes Frog behavior at any time it eats the Flys.  
**Requirements:** Tongue Grab is launched at any group of 3+ stacked Flys on one place.  
**Effect:** Frog keeps tongue exposed for up to 5 seconds, allowing player to harm frog. If player does not harm the frog, it will enter into sluggish mode, where it slows attack frequency. Sluggish mode ends once it takes damage.  
While Frog is in sluggish mode, it can be climbed on. Enabling player to use more powerful strike against the Frog.
**Frequency:** Based on player ability to stack the flys intentionally or unintentionally.  
**Note:**  
Idea behind Feeding time is to create a opportunity cost, either deal small instant damage, or be able to reach the frog.
7. Fly  
**Description:** Flys fly around and buzzes. Individual flys split off every 3-5 seconds from the swarm. Individual flys linger around for up to 10 seconds, then merge back into the swarm. Additionally, fly can also spawn around the any lilies.       
**Requirements:** Phase 2 and 3.  
**Effect:** None. On hit drops down and can be grabbed. Picked up fly can be thrown, similiarly to the pebble. Thrown fly is sticky and stucks to first object it hits.  
**Frequency:** 3 - 6 individual flys should be present on the battlefield.  

**Boss Behavior:**  
Frog attacks the player with maximum frequency, while obeying the rules for each of his attacks.  
When Frog chooses next platform, it prefers the platform on the right.  
When Frog is forced away from platform, it will always destroy it.  





