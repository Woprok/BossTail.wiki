
## Phase 3 – Volcanic Chaos (Extension Phase, This is not a part of MVP)
### Transition
Large amount of bubbles appears, blocking vision, once it disappears the battleground is changed to volcanic area.
Flys are transformed into Burning Flys. Frog appears more hellish and furious.

### Concept
The culmination of player efforts, pissed off the Frog. It's now enraged and uses everything to kill player.  
Player is now fightining agaisnt the time as Frog slowly transforms environmnet into unsurvivable hell.  

### Challenges
Most of the frog attacks are now themed with fire in addition to their previous effects.  
Additionally, from has few new attacks that allow it to immediately change platform.  

### Player Goals
Defeat the Frog, before all platforms are destroyed or engulfed in flames.  

### Environment
**Stone Platform** - Same as in previous phase.    
**Stone Platform Shards** - Smaller stone platforms appearing around the middle. Each have multiple spikes around it.   
**Volcanic Lily Pads** - Lilies that slowly burn away and regrow. Burning Flys flying around. Each volcanic lily pad has few spikes from different angles, forcing player to be careful, choosing from which direction to land on them. Instead of sinking, they can set player on fire.  
**Superheated Bubbles** - Occasionally, group of bubbles emerges from the water. The frequency is tied to Frog HP. The less HP, more bubbles appear. Mechanically, they are same as Frog Bubble attack, only they are not targeting player, instead they surround the platform, player is currently at.   
**Burning Status** - Player can be set on fire, by standing on lily pads for 3 seconds or by being hit by the attacks.  
While player is on fire, gains 100% bonus to movement and takes damage overtime.  

### Layout
![p3](https://github.com/user-attachments/assets/41244ed3-a3a1-46f0-81be-caec6ec341d8)

### Phase Behavior
Frog is continuously attacking player and running away from him.  
This phase combines all available behaviors. Elements from both subphase and both phases reappear as integral part of this phase.  

**End Conditions:** Frog healthbar is fully deplted.  
**Mechanics:** 
1. Ground Slam  
**Changes:** Effect now also generates small areas of pernament fire.  
2. Swarm of Flys   
**Changes:** Two swarms are present and navigate around the battlefield. Both swarms fly between outer 8 stone platforms.  
1st Swarm navigates between odd platforms in clockwise direction. 2nd Swarm navigates between even platforms in counter clockwise direction.  
If player is close to the swarm it will start chasing the player until he reaches platform that does not belong to the swarm. 
3. Spit Attack  
**Changes:** No longer slows player and no longer prevents jumping. Instead sets player on fire for 2 seconds and pernamently sets the platform it landed on fire.  
4. Tongue Swipe & Push Attack  
**Changes:** Leaves temporary trail of fire, that lasts 5 seconds. Each hit object is set on fire.
5. Tongue Grab & Throw    
**Changes:** Always targets swarm, if it's nearby (at max 1 platform away).  
6. Feeding Time   
**Changes:** If frog does not take damage fast enough while in sluggish mode, it will heal. Eating swarm restores up to 25% HP. The amount healed scales with missing HP. (Frog < 10%) => 25%. (Frog >= 50%) => 5%.     
7. Fly   
**Changes:** Replaced by Burning Fly. Burning Fly sets player on fire, if hold for more than 1.5 second.  
8. Swimming Charge   
**Description:** Frog jumps into the lava and charges the player.  
**Requirements:** Always.  
**Effect:** On hit platform is destroyed. If the platform is Stone Platform Shard or Volcanic Lily Pad, charge continues to current player location. Small stone platforms are destroyed pernamently, Volcanic Lilies regenerates much slower after being hit.    
**Frequency:** 40 second cooldown. This attack is always used on cooldown.  
**Interruptable:** Interuppted by initiating hitting large platform.   
9. Swimming Bubble Burst   
**Description:** Frog launches massive bubble strike on player.  
**Requirements:** Eligible when Frog is swimming and charge ended.    
**Frequency:** Once per Swimming Charge.    
**Effect:** Frog creates group of 5 Superheated bubbles aimed at player. Once this attack ends, Frog immediately jumps on closest valid platform.  
10.  Furious Jumping Strike  
**Descriptions:** Frog jumps and slams around. Leaving destruction behind.    
**Requirements:** Always.  
**Frequency:** 75 second cooldown. Second highest priority behind Swimming Charge.   
**Effect:**  Frog jumps clockwise or counter-clockwise around the platforms for 15 seconds. Each landing creates weaker version of the slam, that damages platform by 1/4 of total platform health. Additionally, all platforms that are pernamently on fire are destroyed. 
**Interruptable:** Interuppted by initiating Feeding time.    

**Boss Behavior:**  
Platforms on Fire are no longer valid target for frog to land on. Additionally, platform that are pernamently on fire are destroyed during the Furious Jumping Strike. Swimming Charges are meant to destroy large platforms. 

Each time frog takes HEAVY Damage, it will jump up to 4 times to reach valid platform fartherst away from the player. In other words, platform on opposite side of battlefield. Same behavior is when platform that frog stands on collapses due to Frog attacks.  

Volcanic Lilies last less time as frog healths drops. Making it more and more difficult to safely navigate between platforms.  

Boss behavior is determined by the above mentioned mechanics and their behaviors as defined in this or previous phases.







