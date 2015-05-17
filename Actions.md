An action is something that effects the game in some way. **Only one action can be performed per turn**, so choose wisely. Here is the complete list of actions:

* `warrior.walk(direction)`:

  > Move in given direction (forward by default).

* `warrior.attack(direction)`:

  > Attack a unit in given direction (forward by default).

* `warrior.rest()`:
  
  > Gain 10% of max health back, but do nothing more.

* `warrior.rescue(direction)`:
  
  > Rescue a captive from his chains (earning 20 points) in given direction (forward by default).

* `warrior.pivot(direction)`:
  
  > Rotate left, right or backward (default).

* `warrior.shoot(direction)`:
  
  > Shoot your bow & arrow in given direction (forward by default).


**NEW** in *intermediate* tower:

* `warrior.bind(direction)`:
  
  > Binds a unit in given direction to keep him from moving (forward by default).

* `warrior.detonate(direction)`:
  
  > Detonate a bomb in a given direction (forward by default) which damages that space and surrounding 4 spaces (including yourself).

* `warrior.explode()`:
  
  > Kills you and all surrounding units. You probably don't want to do this intentionally.

NOTE: The possible directions for actions and senses are `'forward'`, `'left'`, `'right'` and `'backward'`.