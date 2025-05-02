For testing we need 2nd phase to work without the 1st. I was getting error, when I started in SecondPhase.
TODO: Make boss feel more like a boss, instead of just giant dummy that shoots

## Frog
### Size 
It's supposed to be a boss. Current size makes it look like mob.
Make it twice as big. It was intended to be able to hit different spots, current size does not align with that vision.

### Spit Acid
![image](https://github.com/user-attachments/assets/ea1d3555-2c5b-492e-89eb-120fb78efde2)
Area is too small. Triple it.
On hit acid area needs to be created.
It's going to stay permanently.

### Swimming Bubbles
Needs to stop for longer +- 3 seconds and continuously fire bubbles on the player.
Bubbles should be bigger and slightly slower.
This will clear acid from the platforms.

### Transition to Swimming
TODO CONSIDER IF WE WANT TO CHANGE THIS BEHAVIOR
_Large boulders are not spawned, when boulders were present on the platform. Old boulders are thrown away, thus new should spawn._

### Swimming  
swim phase takes too much time from the combat.

### Tongue Swipe & Grab
Hard to determine at the moment as the lack of any attack indication make this hard.
As the frog looks too passive at the moment we will enable both attacks sooner.
Tongue Swipe should be enabled at 75%
Tongue Grab should be enabled at 45%

### Swarm of Flys
Should be 10+ fly in spherical shape
They should surround player (we can disable collision and make the sphere larger, when close to player) and they should definitely not push player away.

## Player

### Double Jump
- REMOVE, We don't need double jump. Increase the jump distance.

### Dash
- Dash needs maximum travel distance.
  - At the moment dash allows player to gain too much speed. Allowing him to dash to much, making it hard to predict where the dash will end.
