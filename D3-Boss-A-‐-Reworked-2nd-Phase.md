# Phase 2 - The Boiling Swamp

## Main Concerns:
- Platforms are not being destroyed. We could adjust it by destroying them faster, but that introduces more problems.
- Frog needs to be more aggressive and we want to avoid creating a turret.
- Fight needs to be intuitive, e.g. feeding mechanic is hidden from player and player has no way of figuring it out
- Fly needs to act as minion
- Boss fight was poorly designed and split into 3 phases, now that we have only 2, it's lacking as 3rd phase had in a way most dynamic parts. Including boss healing.

For context this is current arena from top:
![image](https://github.com/user-attachments/assets/85ab2ec3-a89e-4451-ab3c-4358e0bdfea5)

#### Superheated Bubbles are mostly pointless
`Superheated Bubbles - Occasionally, group of bubbles emerges from the water. The frequency is tied to Frog HP. The less HP, more bubbles appear. Mechanically, they are same as Frog Bubble attack, only they are not targeting player, instead they surround the platform, player is currently at.`

This never comes to a play and just exists.

#### Ground Slam is too rare
Frog does ground slam every 5 - 10 seconds, but as fight goes on, its clearly too little and platforms stays alive.

#### Fly are annoying and definitely not intuitive
We saw it, even if we fixed the collision it would still be unintuitive to player.
Additionally, we want to turn them into a minion that helps frog.

#### Frog behaves too much like dummy

## Proposed Changes:
Originally, this was meant to be just small tweaks. But I have decided to make it more effort to make it more fun and reasonable.
Overall this should still be simple to implement. We are not adding new attacks or anything that would require too much art work.

### Armored Frog
#### Issue: Frog Durability
#### Solution: We will use two sub-phases again
Frog will switch between:
- Normal State
- Armored State (Ideally, we will paint it to look like covered by Ice or something)

In normal state frog takes damage as is.
In armored state frog has additional healthbar.

Requires:
- Second Material to change frog visual
- Second Healthbar
- Some code to support this.
- In this state frog will prefer to eat fly over everything else
- Transformation occurs at either specified event or 20-25% hp missing

### Fly Eating
#### Issue: Unintuitive and very useless
#### Solution: Simplified to match player expectation
Frog will now:
- eat single fly
- if fly is thrown at the frog it will eat it (or very close proximity), extend tongue and enter sluggish mode
- frog will try to reach the place where fly was thrown, (frog might throw tongue in player direction)
- Eating fly will restore 20% HP

Fly Swarm
- now act as unified entity with single health
- on death drops throwable fly

Fly (for consideration)
- no longer drops pickable fly on death

- Frog will eat single Fly
- Frog will extend tongue, if Fly is thrown at it
- Frog will restore health each time it eats Fly
- Frog will seek Fly to restore health after certain amount of damage taken

### Ground slams is too rare and it effect of breaking has no effect
#### Issue: Frog is not as threatening as it should be
#### Solution: Frog will be more aggressive with attacks

Slam is no longer restricted to just stone platforms. Slam can be used on middle Lily platform.

- Frog needs to be able to slam on the central lily pad
- When Frog slams, the lily will sink into a water and slowly regain buoyancy
- The sink lily pad will immediately drown a player
- Frog remains on sink lily pad, it's big so it doesn't matter
- Goal is to force player away from the Frog
- Frog on central lily pad is much more aggressive, cooldown between attacks will be reduced. So it looks more like attack chaining from Frog side

### Pathfinding Changes
- Frog can move through all platforms, but can stay only on the large platforms (I think this is current behavior, just verify this)

### Ground Slam, Bubbles and Platforms
- Slam destroys the platform as is in current version.
- From center we will throw bubbles on one of the inner (1-8) and one of the outer (9-20). Going clockwise or counter-clockwise infinitely.
Frequency fast enough so it looks threatening (e.g. something like 1 per second ? might need to be tweaked to lower, larger value)  
- Superheated bubbles from this can injure the frog. Should deal reasonable amount of damage like 20% so it's rewarding if player manages to lure Frog into this.
![image](https://github.com/user-attachments/assets/ac9cc555-23c8-4ef1-8137-f5c3ae89882d)  
![image](https://github.com/user-attachments/assets/f70250fe-46d7-4260-88f1-9aca8bf17aba)  

Summary:
- Large stone platform breaks into 4 smaller platforms + 1 additional bubble spawner
- Bubble spawner spawns 2 bubbles every second
- 1st spawned bubble is aimed at inner circle (in order 1->2->...->8->1)
- 2nd spawned bubble is aimed at outer circle (in order 9->10->...->20->9)
- Bubble deals 20% damage to player and frog, no launching away, both just take damage
- if Frog has special health, it will take more damage from this, additional 30% (total 50%)
- Once Frog breaks the stone platform. Frog will gain secondary health (it's prepared, so just set the current value to 100)

### Frog luring to positions
- Goal is to allow player to lure frog anywhere that kind of makes sense. 
- Frog can be lured only on stone platforms and stone platform shards. 
- Frog lured on spike platform, will take damage 10%
- Mechanic is same, player needs to throw dead fly on the platform. Frog will after a while create a path and run through all fallen fly to collect them. 
- Frog will not stay on small lilies. Instead frog will move to central lily after that.

![image](https://github.com/user-attachments/assets/e3960dc6-dab2-44cc-991c-e77cc4f9f52c)


### Fly and Lily Pads
- Fly spawns slowly overtime at Lily Pads (the one with flower)
- Fly spawn frequency every 2-8 secs (Define as MIN_TIME, MAX_TIME, random number from interval)
- First Fly forms swarm
- Additional Fly enlarges the swarm
- Once Swarm has 10 members (make the number configurable ?) additional fly will not be spawned ?
- Swarm that has at least few members will drop fly on death

### Frog stunning / sluggish mode
- Frog will be stunned after the Frozen phase is ended
- Allowing player to lot of deal damage

### Environment Story / Hints
We need visual / gameplay clue for Frog eating and Frog luring to position

- Lily pad with acid/stink spray that has no fly around it
  - Suggesting that Fly spawning can be disabled by striking the flower lily pad with Frog acid attack
- Swarm stacking occasionally one of the fly itself at platform ?
  - Frog will do feeding time on that platform
  - Suggesting that Fly can be dropped at some place and Frog will eat them

### Frog reacts to damage
#### Issue: Frog in current form does not react to damage
#### Solution: Frog with subphase reacts to damage by changing
- Fight is kind of like just doing dps check, and we don't have damage rotation to make it fun
- Thus the sub-phase works as break to make it less of dps and more of use of environment and learing frog behavior