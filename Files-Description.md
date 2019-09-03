**List of all files**
* GameResources.vb

Gets a Font Loaded in the Resources

Gets an image loaded in the Resources

Gets a sound loaded in the Resources

Gets the music loaded in the Resources

The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

* GameState.vb

The GameStates represent the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.

* HighScoreController.vb

Controls displaying and collecting high score data.

* UtilityFunctions.vb

This includes a number of utility methods for drawing and interacting with the Mouse.

This is in the Model folder

* Player.vb

Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

* ResultOfAttack.vb

The result of an attack.

* SeaGrid.vb

The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdapter.vb

The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

* Ship.vb

A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It is able to add tiles remove hits taken and if it's deployed and destroyed.

* ShipName.vb

The names of all of the ships in the game

* Tile.vb

Tile knows its location on the grid, if it is a ship and if it has been shot before

* TileView.vb

The values that are visible for a given tile.



* MenuController.vb

The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, the game menu and the settings menu.

This is in the Resources folder
* Font folder

This folder contains the font of the game.

* Images folder

This folder contains all the images of the battleship game.

* Panels folder

This folder contains the FileDialog of the battleship game.