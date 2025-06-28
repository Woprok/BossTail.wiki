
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




