# Overview
Character will move in 3D space from 3rd person perspective.

Goal is fast & responsive movement. Movement should never feel restrictive or punishing.
Character needs to be able to react and dodge fast projectiles and attacks with short wind-up period.
Additionally large part of the gameplay is movement, thus we expect to utilize lot of platforming in boss fights.

Different movement across different games:  
https://www.youtube.com/watch?v=d8NqxK6xsgA&list=PL9omQmxvu8uRHgYUxL4gKyNYXy1I-JuXC  
In general our aim is for Character movement that feels Light, Dynamic and is Precise.
Thus the character animations need to feel dynamic and fast. Game has to avoid system such as stamina that can severely slow down the movement.
Slow or long animations play big part in making it feel slow or sluggish / unresponsive. 

## Movement  
Player can move character in 3D world in any direction. 

## Controls:
* WASD - navigation in world
* Space - jump
* Shift - dash
* Ctrl - crouch / slide

## Jump

Player can jump from ground. Holding jump button increases jump height. Player should be able to control his direction in the air, so character can land or change landing destination.

### Air Movement
Player can jump and change direction mid air. Player should be able to change movement direction in air, including fully reversing it to land on ~same spot as he started the jump from.

### Force Landing
Player can end the jump / force landing at any point. Increasing vertical speed down to maximum.
On impact player can destroy fragile platforms, floor or deal damage to some enemies.

### Coyote Time
Player does not need to be punished for wrongly timing the jump from edge, so small time ~0.1 sec to allow jump during the fall.


## Dash

Player can dash once in a while (~1.5 cooldown, 0.5 duration of dash), allowing him move in direction he is facing, closing larger distance "instantly"
Player is not immune during the dash 

## Crouch

Player can crouch, reducing his height by half. 
Pressing crouch while moving character will slide along the ground
Player is not immune during the slide