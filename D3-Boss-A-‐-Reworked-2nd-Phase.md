# Phase 2 - The Boiling Swamp

## Main Concerns:
- Platforms are not being destroyed. We could adjust it by destroying them faster, but that introduces more problems.
- Frog needs to be more aggressive and we want to avoid creating a turret.
- Fight needs to be intuitive, e.g. feeding mechanic is hidden from player and player has no way of figuring it out
- Fly needs to act as minion
- Boss fight was poorly designed and split into 3 phases, now that we have only 2, it's lacking as 3rd phase had in a way most dynamic parts. Including boss healing.

For context this is current arena from top:
![image](https://github.com/user-attachments/assets/85ab2ec3-a89e-4451-ab3c-4358e0bdfea5)

### Superheated Bubbles are mostly pointless
`Superheated Bubbles - Occasionally, group of bubbles emerges from the water. The frequency is tied to Frog HP. The less HP, more bubbles appear. Mechanically, they are same as Frog Bubble attack, only they are not targeting player, instead they surround the platform, player is currently at.`

This never comes to a play and just exists.

### Ground Slam is too rare
Frog does ground slam every 5 - 10 seconds, but as fight goes on, its clearly too little and platforms stays alive.

### Fly are annoying and definitely not intuitive
We saw it, even if we fixed the collision it would still be unintuitive to player.
Additionally, we want to turn them into a minion that helps frog.

## Proposed Changes:
Goal is to make simple changes that make it 

### Ground Slam, Bubbles and Platforms
Slam destroys the platform.
From center we will throw bubbles on one of the inner (1-8) and one of the outer (9-20). Going clockwise or counter-clockwise infinitely.
Frequency fast enough so it looks threatening (e.g. something like 1 per second ? might need to be tweaked to lower, larger value)
![image](https://github.com/user-attachments/assets/ac9cc555-23c8-4ef1-8137-f5c3ae89882d)
![image](https://github.com/user-attachments/assets/f70250fe-46d7-4260-88f1-9aca8bf17aba)

Superheated bubbles from this can injure the frog. Should deal reasonable amount of damage like 20% so it's rewarding if player manages to lure Frog into this.

Summary of changes:
- spawn object that spawns bubbles
- object spawns 2 bubbles and throws them at specified location inner (1-8) and outer (9-20)
- bubble deals damage to both player and frog for 20% of HP

### Frog luring to positions
Goal is to allow player to lure frog anywhere that kind of makes sense. 

Frog can be lured only on stone platforms and stone platform shards. 
Mechanic is same, player needs to stack few dead fly on the platform. (3 can stay, ideally make it exposed, so we can try it with different value)

![image](https://github.com/user-attachments/assets/e3960dc6-dab2-44cc-991c-e77cc4f9f52c)

The whole use of tongue to eat is kind of wonky and I suggest to go away with it.
Instead frog will just jump on a platform and consume all dead fly that overlap with the hitbox.

### Fly and Lily Pads
- Fly spawns slowly overtime at Lily Pads (the one with flower)
- Fly spawn frequency every 2-8 secs (Define as MIN_TIME, MAX_TIME, random number from interval)
- First Fly forms swarm
- Additional Fly enlarges the swarm
- Once Swarm has 10 members (make the number configurable ?) additional fly will not be spawned ?

### Frog and Central Lily needs to work with Slam
One of the main objectives is to make Frog more threatening
- Frog needs to be able to slam on the central lily pad
- When Frog slams, the lily will sink into a water and slowly regain buoyancy
- The sink lily pad will immediately drown a player
- Frog remains on sink lily pad, it's big so it doesn't matter
- Goal is to force player away from the Frog
- Frog on central lily pad is much more aggressive, so the attack frequency needs to be higher for tongue swipe. We might go as far as removing the cooldown.
- Once frog takes enough damage it will sink the lily / or time based.

### Frog healing
- Frog will initiate feed time exclusively from central lily
- Frog will target swarm
- Frog will heal 20% HP

### Frog stunning / sluggish mode
- TODO changes

### Environment Story / Hints
We need visual / gameplay clue for Frog eating and Frog luting to position

- Lily pad with acid/stink spray that has no fly around it
  - Suggesting that Fly spawning can be disabled by striking the flower lily pad with Frog acid attack
- Swarm stacking occasionally one of the fly itself at platform ?
  - Frog will do feeding time on that platform
  - Suggesting that Fly can be dropped at some place and Frog will eat them


### Frog & Fly
- Frog will eat single Fly
- Frog will extend tongue, if Fly is thrown at it
- Frog will restore health each time it eats Fly
- Frog will seek Fly to restore health after certain amount of damage taken


### Frog reaction
- Frog needs to react to taking damage in 2nd phase