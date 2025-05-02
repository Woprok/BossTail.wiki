List of problems:

## Player
* Double jump is not intended [Issue](https://github.com/Woprok/BossTail/issues/43)
* Dash needs maximum travel distance.
  - At the moment dash allows player to gain too much speed. Allowing him to dash to much, making it hard to predict where the dash will end. 
  - Same problem noticed by player [Issue](https://github.com/Woprok/BossTail/issues/42)

## Frog Boss
* Frog does not feel threatening due to size [Issue](https://github.com/Woprok/BossTail/issues/14)
> It's supposed to be a boss. Current size makes it look like mob.
> Make it twice as big. It was intended to be able to hit different spots, current size does not align with that vision.
* Frog behaves like big dummy
* Spit Acid  
![image](https://github.com/user-attachments/assets/ea1d3555-2c5b-492e-89eb-120fb78efde2)
> Area is too small. Triple it.
> On hit acid area needs to be created.
> It's going to stay permanently.
* Swimming Bubbles
> Needs to stop for longer +- 3 seconds and continuously fire bubbles on the player.
> Bubbles should be bigger and slightly slower.
> This will clear acid from the platforms.
* Swimming phase is too long
> will be tweaked with parameters
* Tongue Swipe & Grab
> Lacked animations, with animations it's better
> Still behaves strange
> Frog needs to be more active
> Needs to be tweaked to appear sooner: Tongue Swipe should be enabled at 75%
> Needs to be tweaked to appear sooner: Tongue Grab should be enabled at 45%
* Boulders and Swimming
> It's too hard to hit the frog, this will be tweaked.
> I am not sure if we fixed the boulders disappearing, so I need to double check that.
* Missing Minion
> Design is still pending as we need to iron out bugs first
* Swarm of Flys
> Should be 10+ fly in spherical shape
> They should surround player (we can disable collision and make the sphere larger, when close to player) and they should definitely not push player away.

## Tutorial Boss
* Core issue in tutorial flow is difficulty that's being tweaked.
* Primary issue in understanding is around the Mini-Dummy, that has priority to be changed [Issue](https://github.com/Woprok/BossTail/issues/21)
> Issue is that the part of slash & throw is very hard to understand for player. Mini-Dummy also makes it hard to understand how to go around it.
* Tutorial Text are very bad
> Current text needs to be improved
* All actions available from start (This is note and should be ignored, we are not making changes here)
> It's probably slightly bad to allow attack from start, but I prefer giving player full control and just telling him where and how to use it.
> This should leave some sense of agency and discovery to player, even if it feel stupid when tutorial explains to him something that he already found out.
