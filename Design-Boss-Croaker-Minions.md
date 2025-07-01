# Croaker and Minions 
Introduce minions to the Croaker boss fight to increase difficulty, reduce downtime, and utilize environmental storytelling.

### Implemented Concept: Fly & Swarms
- Individual flies do not pose a threat to the player on their own.
- Flies group into swarms.
- Multiple swarms in the level. Each with a Lily Flower sets as home.
- Swarms:
   - Chase the player if the player is near the swarm’s home position.
   - Can interact with the boss by sending a large fly that heals the boss on contact.
   - Can be dispersed by the player via attacks, temporarily disabling their behavior.
   - Is slowly rebuild, when destroyed.

#### Swarm Behaviors
Each swarm has a home defined by flower.  
Flower spawns flies overtime. Interval is defined, e.g. 5 secs.  
Swarm is meant to be slightly annoying and force player to move.  
Swarm can be harmed, but for all purposes it's immortal entity.  
When swarm is harmed, it will remove flies from itself and take a time to regroup.  

Swarm has following states:
* BUZZING
   - Swarm circles around the home position
   - Swarm can split off individual fly and send it to heal the boss
   - Split off requires swarm to reach certain size e.g. 10 flies and has cooldown e.g. 30 secs
* CHASING
   - Chases player around and deals damage to player, if it's in swarm area
   - Deals continuous damage to player every 0.5 secs - 1.0 secs. 
   - Swarm will chase around only if it's big enough, e.g. 6 flies
* DISPERSED
   - Does not exists and is transported to swarm home to assemble
   - Can be caused by throwing pebble at the swarm or by other attacks

#### Fly Behaviors
Fly is small harmless flying creature on it's own.  
Flies are spawned at the lily flowers and seek their home / closest swarm.
 
Fly has following states:
* FLYING
    - Idle fly around the home position - the lily flower
* NAVIGATING
    - Moves toward the home swarm
    - Once it reaches the swarm, becomes part of it.
    - If it can't join the swarm, it will turn to flying.
* SWARMING
    - Is following swarm position
    - Tries to reach it's predefined position in the swarm
    - Can leave swarm, if swarm is attacked
* SACRIFICE
    - Expelled from the swarm with goal to move toward the player, can't escape this state
    - Moves to the boss
    - Can be intercepted by player
    - Heals boss on contact
* DEAD
    - Can be picked up by player
    - Inactive and removed from swarm, does nothing until it's de-spawned or picked up

### Preliminary Concept: Mini Frogs
#### Behavior Ideas
- Always swimming in water
- Can shoot bubbles at the player
- Can throw large boulders onto platforms

#### Design Goals
- Shift more swimming behavior to small frogs, allowing the main frog to remain on the platform and act more aggressively.
- Support environmental storytelling:
   - Defeating small frogs could enrage the main frog, leading to phase transitions or more aggressive behavior.

### Preliminary Concept: Large Fly 
#### Behavior Ideas
- Cannot be killed in a single hit
- Requires ranged attacks to defeat
- Flies in open space, reducing the need for complex navigation
- Pursues the player, potentially with advanced behavior (e.g., attempting to carry the player away)

#### Design Goals
- Annoy player and make it harder to attack the boss