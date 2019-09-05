Investigation and report on the length of the code documentation. All of the codes are documented properly, except for two classes, which are GameLogic class and GameResources class.

In the src file, it contains all the source code the Battleships Game. In this folder it contains:

- DeploymentController class: Controls the players&#39; actions during the deployment phase.
- DiscoveryController class: Handling the battle phase.
- EndingGameController class: Responsible for managing the interaction at the end of the game.
- GameController class: Responsible for controlling the game, managing user input, and displaying the current state of the game.
- GameLogic class: Execution class for the display and music logic of the Battleships game.
- GameResources class: Declaration class for the display, source files (such as images, music, background, messages) taken from Resources folder

- GameState class: Represent the state of the Battleships gameplay. This class is used to control the actions and view displayed to the player.
- HighScoreController class: Controls displaying and collecting high score data.
- MenuController class: Handles the drawing and user interactions from the menus in the game. Include the main menu, game menu and settings menu.
- UtilityFunctions class: Class to include a number of utility methods for drawing and interacting with the MOUSE pointer.


In the src folder, there is another Model folder, which contains such classes:

- AIHardPlayer: A type of player. This class will know directions of ships when it has found two ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. The ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

- AIMediumPlayer: A type of AIPlayer where it will try and destroy a ship if it has found a ship.
- AIOption: The class provide the options of different AI levels.
- AIPlayer: A type of player. It can randomly deploy ships, and it also has the functionality to generate coordinates and shoot at tiles.
- AttackResult: Gives the result after a shot has been made.
- BattleShipsGame: The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
- Direction: The direction the ship can be oriented.
- ISeaGrid: Defines the read-only interface of a Grid. This allows each player to see and attack their opponent&#39;s grid.
- Player: Player has its \_PlayerGrid, and can see a \_EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.
- ResultOfAttack: The result of an attack.
- SeaGrid: The SeaGrid is the grid upon which the ships are deployed. The grid is viewable via the ISeaGrid interface as a read-only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.
- SeaGridAdapter: The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
- Ship: A Ship has all the details about itself — for example, the ship name, size, number of hits taken and the location. It&#39;s able to add tiles, remove, hits taken and if it&#39;s deployed and destroyed.
- ShipName: The names of all of the ships in the game.
- Tile: Tile knows its location on the grid, if it is a ship and if it has been shot before.
- Tile view: The values that are visible for a given tile.