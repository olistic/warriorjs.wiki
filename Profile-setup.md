Run the `warriorjs` command to setup your profile. This will search for a warriorjs directory in your current location, and ask you if you want to create one in case it doesn't exist. Next, you will have to pick your warrior's name and the tower in which you want to play. Finally, your profile's directory will be created.

Inside the newly created directory, you will find a Player.js file containing this:

```javascript
class Player {
  playTurn(warrior) {
    // Cool code goes here
  }
}

global.Player = Player;
```

Next to the Player.js file is the README file, which will change as you progress in the game describing the level you are currently in.