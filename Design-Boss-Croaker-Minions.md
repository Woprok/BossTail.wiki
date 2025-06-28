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