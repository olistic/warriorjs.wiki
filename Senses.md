A *sense* is something which gathers information about the floor. You can perform senses as often as you want per turn to gather information about your surroundings and to aid you in choosing the proper action. Here is the complete list of senses:

* `warrior.feel(direction)`:
  
  > Returns a `Space` for the given direction (forward by default).

* `warrior.health()`:
  
  > Returns an integer representing your current health.

* `warrior.look()`:
  
  > Returns an array of up to three `Spaces` in the given direction (forward by default).

**NEW** in *intermediate* tower:

* `warrior.directionOfStairs()`:

  > Returns the direction the stairs are from your location.

* `warrior.directionOf(space)`:

  > Pass a `Space` as an argument, and the direction to that space will be returned.

* `warrior.distanceOf(space)`:

  > Pass a `Space` as an argument, and it will return an integer representing the distance to that space.

* `warrior.listen()`:

  > Returns an array of all spaces which have units in them.

Since what you sense will change each turn, you should record what information you gather for use on the next turn. For example, you can determine if you are being attacked if your health has gone down since the last turn.