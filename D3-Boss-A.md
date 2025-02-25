#B oss Fight: The Abyssal Croaker (The Giant Frog)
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
  
  