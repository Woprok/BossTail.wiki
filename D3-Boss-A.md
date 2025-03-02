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











# OLD slowly being rewritten


# Boss Fight: The Abyssal Croaker (The Giant Frog)
## Concept Summary
A massive, unpredictable frog dominates a hazardous swamp, forcing the player to navigate unstable terrain while managing its erratic jumps, powerful tongue attacks, and environmental dangers. As the battle progresses, the swamp itself transforms into a boiling pit and eventually a volcanic nightmare, adding new movement and survival challenges.

**Theme:** Frog, bubbles, fly, swamp, water

## Phase Breakdown
### Phase 1 – Awakening the Slumbering Giant
**Setting:** A serene swamp with floating lily pads and sturdy stone platforms.  

**Boss Behavior:**  

The frog lazily rests in the middle of the pond.  
Upon being disturbed, it becomes aggressive but remains somewhat sluggish.  
Moves between solid platforms after being hit, randomly or in a set pattern.  
**Player Objective:**  

Reach the frog by jumping across floating platforms.  
Deal damage while avoiding its first set of attacks.  
**Boss Attacks:**  

- **Spit Attack:** A glob of sticky liquid that slows movement and deals damage.  
- **Tongue Grab:** The frog attempts to snatch and throw the player away. The extended tongue remains vulnerable for a short window.  
**Platform Mechanics:**  
Stone platforms are stable and unbreakable.  
Lily pads float but can sink if stood on for too long or if damaged by the frog’s attacks or player damages them.  

Environment:

5 stones platform in X shape. Several lilies around in various distances from each other.  

### Phase 2 – The Boiling Swamp
**Setting:** The once-tranquil pond begins to boil, with bursts of superheated bubbles rising to the surface.  
Water level is lowered, adding vertical challenges.

**Boss Behavior:**  

The frog now occupies a higher position, requiring vertical jumps.   
It becomes more erratic, aggressively knocking the player back after each successful hit.   
It actively moves towards clusters of flies if they are grouped together.   
**Player Objective:**   

Use bouncing bubbles and remaining platforms to reach the frog.  
Avoid scalding bursts and plan jumps carefully.  
**Boss Attacks (New Additions):**  

**Bubble Burst:** Exploding steam pockets that send the player flying if touched.  
**Ground Slam:** The frog smashes the platform it lands on, shaking nearby surfaces.  
**Unique Mechanics – The Fly**

Flies can be knocked out of the air, picked up, and thrown.
If a fly lands within the frog’s reach, it will attempt to eat it with its tongue.
If multiple flies are stacked in an area, the frog will move toward that location. (TODO: Find a way to signal this to the player.)

Environment:  
Spikes on the sides of platforms.  
Lilies and stone platforms remains, additional platforms are revealed as the water level dropped

### Phase 3 – Volcanic Chaos
Setting: The swamp has inexplicably turned into a volcanic pit, with pools of lava replacing the water.

Boss Behavior:

The frog, now desperate, leaps between remaining solid ground, with fewer safe zones.
Avoiding its attacks becomes increasingly difficult due to unpredictable terrain shifts.
Player Objective:

Use precise timing and platforming to reach the frog while avoiding lava surges.
Avoid the erupting lava bubbles, which explode in large areas.
Boss Attacks (New Additions):

**Lava Spit:** A burning projectile that lingers and ignites platforms.
**Eruption Jump:** The frog creates a shockwave when landing, causing platforms to shift or sink.
**Final Frenzy:** In the last moments of the fight, the frog leaps erratically, forcing rapid repositioning.


## Unique Elements & Features
Platforming focus: Each phase forces the player to adapt to changing movement challenges.
Environmental progression: The setting escalates from a swamp to a boiling lake, then a volcanic battlefield.
Strategic fly mechanics: The frog can be baited using flies, creating opportunities for player-controlled positioning.
Persistent attacks: Each phase adds new attacks while retaining previous ones.


## Boss Behavior
1. Phase  
Frog stays on his initial platform until hit.
On hit he selects closest platform on the left or right and jumps to it.
If player reaches him within X=10 seconds, he will jump again.  
  
Frog starts spitting on player after being hit first time in regular intervals (cd for spit attack is Y=5 seconds)  
Frog starts using tongue to throw/push back player after being dropped to <=50% of HP. Frequency is as often as player reaches another platform closer to the boss.

  
2. Phase  

Frog no longer waits for player to hit her. Frog jumps around the platforms in clockwise way. Each time frog leaves the platform it collapses in 1 second and crumbles. Platforms reappears after additional two platforms are destroyed.  
Bubbles appear near player current platform, in such a way that they actively hinder the path to frog.
Flys spawn on pods and fly around them. Spawned flys are ignored by the frog, unless they are very close to player. In which case the frog will actively try to hit player and then move to catch the fly.
  
  
3. Phase  
  
  