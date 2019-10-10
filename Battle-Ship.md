Welcome to the BattleShip wiki!

1. [Team and Title Details](#Team-and-Title-Details)
2. [Overview of the Gameplay](#Overview-of-the-Gameplay)
3. [Game Screen and Flow](#Game-Screen-and-Flow)
4. [User Interface](#User-Interface)
5. [Gameplay](#Gameplay-Of-BattleShip) 
6. [Assets](#Assets)
7. [Functional Issues](#Functional-Issues)
8. [Useful tools](#Useful-tools)
9. [Files Description](#Files-Description)
10. [Extended Features](#Extended-Features)
11. [Unit Testing](#Unit-Testing)
## Team and Title Details
**Title of the game: Battle Ship**

Team member 1’s: Duc Thanh Nguyen 101816185

Team member 2’s: Vincent Abraham Taufik 102614403

Team member 3’s: Tien Phu Ngo 102259710

Team member 4’s: Pulsokunreangsy Khut 101892729

## Overview of the Gameplay

The game is played on four grids, two for each player. The grids are typically square – usually 10×10 – and the individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid, the player records their own shots.

Before play begins, each player secretly arranges their ships on their primary grid. Each ship occupies a number of consecutive squares on the grid, arranged either horizontally or vertically. The number of squares for each ship is determined by the type of the ship. The ships cannot overlap (i.e., only one ship can occupy any given square in the grid). The types and numbers of ships allowed are the same for each player. These may vary depending on the rules.

## Game Screen and Flow

## **Diagram showing design structure of BattleShip:**

To Start the Game (Pressed key) -----> Ship Location (Place ship in the place that the player want) -----> Attack your enemy (Fire the specification location) -----> Scoreboard (Player's scored) -----> Stop the game ( Might Start Again?)

## **Loading Page**
![](https://bit.ly/2HhMHYo)
[Reference](https://www.playstation.com/en-us/games/battleship-ps4/)

## **Main Menu:**
![](https://store-images.s-microsoft.com/image/apps.48410.68190763503362257.7b91f0f7-106b-4f3c-ad9e-a0f35fc5836b.8267c864-f58d-4484-a3bf-320d30a4e0bb?w=672&h=378&q=80&mode=letterbox&background=%23FFE4E4E4&format=jpg)

[Reference](https://www.playstation.com/en-us/games/battleship-ps4/)

## **Gameplay:**
![](https://bit.ly/2Z9S5Yy)
[Reference](https://www.playstation.com/en-us/games/battleship-ps4/)

![](https://bit.ly/2L0DAwf)
[Reference](https://www.playstation.com/en-us/games/battleship-ps4/)

![](https://bit.ly/2zgtYYO)
[Reference](https://www.playstation.com/en-us/games/battleship-ps4/)

![](https://bit.ly/2Z89ReL)
[Reference](https://www.playstation.com/en-us/games/battleship-ps4/)

## **Victory screen:**
![](https://bit.ly/2TSzJoY)
[Reference](https://www.youtube.com/watch?v=OT575JAToMw)

### Start the Game
Player press starts the game then choose between 2 options: player vs player mode or player vs computer mode.

### Ship location
Each player has to locate their ship on the board in the limited time duration.

### Attack your enemies
When the game starts, player 1 would do the first attack by guessing the location of the enemy's ship's location. If player 1 hit the enemy's ship, the enemy's ship will show up and will be crossed by the red cross. If not, the black dot will show up at that location. Who destroy all the enemy's ship first will be the winner.

### Scoreboard
When the game is finished, there will be a victory banner for one side, the other will be defeated. There is also the scoreboard show-up the score of each player.

### Stop the Game
Both players can select "Start again" or click "Exit" to quit the game.

## User Interface

1. [Game Screen](#Game-Screen)
2. [Hit](#Hit)
3. [Miss](#Miss)


## Game Screen
[[https://github.com/Sokunreangsy/BattleShip/blob/master/game%20screen.PNG]]

This is the initial screen seen upon startup of the game. The program randomly placed for the player's ships and the enemy's ships. It is separated into two sides, which is the player's ships are on the left side, and the enemy's ships are on the right side. Player attack enemy by click one area of the enemy side. The player will also see attacks against himself drawn on that side of the screen when he begins to crossfire with the enemy. Finally, his attacks will be shown on the right hand of the screen, the second graph. Attacks will show up a red cross-block if they hit, and a dot with yellow background colour if they miss.

## Hit
[[https://github.com/Sokunreangsy/BattleShip/blob/master/hit%20(enemy's%20ship).PNG]]

This is a screenshot taken when the player's attacks hit on the enemy's ship. It will turn the enemy's area into red cross-block.

[[https://github.com/Sokunreangsy/BattleShip/blob/master/hit%20(player's%20ship).PNG]]

This is a screenshot taken when the enemy's attacks hit on the player's ship. It also will turn the player's area into red cross-block

## Miss
[[https://github.com/Sokunreangsy/BattleShip/blob/master/miss%20(enemy's%20ship).png]]

This is a screenshot taken when the player's attacks miss on the enemy's ship. It will turn the enemy's area into a dot.

[[https://github.com/Sokunreangsy/BattleShip/blob/master/miss%20(player's%20ship).PNG]]

This is a screenshot taken when the enemy's attacks miss on the player's ship. It also will turn the player's area into a dot with yellow background colour.

## Gameplay Of BattleShip

Before the game starts
Each player must
* secretly arranges their ships on their own grid
* the ships can be arranged either horizontally or vertically
* the ships can't overlap. (a ship can't occupy a given square that is occupied by another ship)
* Different Ship have different Sizes

**Class of Ship / Size**
  1. Carrier      _5_
  2. Battleship   _4_
  3. Cruiser      _3_
  4. Submarine    _3_
  5. Destroyer    _2_

(Note: there are many variations of the game, the ships' size and the number of ships allowed on the grid may be different)

The game starts in a series of rounds. Each player takes a turn announcing the square they want to shot at. The opponent will announce whether or not the square is occupied by a ship.

If it's a "hit" the player, who got hit, must mark it on their grid. Each player will keep track of their "hits" or "misses" by marking the square with a red pen for hit and/or another pen can be used to mark a "miss". When all of the squares of a ship have been hit, the player, who owns the ship, announce the sinking ships.
If one of the player's ships have been sunk, that player will lose the game. If both players' ships are all sunk by the round, the game is a draw. 

reference
https://en.wikipedia.org/wiki/Battleship_(game)

## Assets
IMAGES

Main Menu

![](https://camo.githubusercontent.com/f092d34e14b4e2977b145fa2e66dd594cf959ac5/68747470733a2f2f6269742e6c792f3254537a4a6f59)

Loading Game

![](https://camo.githubusercontent.com/e97a859124fe73aee16212033d5b86bd438088ee/68747470733a2f2f6269742e6c792f3248684d48596f)

Battle Ship Map and Types of Ship

![](http://www.excelsupersite.com/wp-content/uploads/2017/02/2015-05-04-12_17_38-ESSE0008-BattleShip.xlsx-Excel.png)



AUDIO

[Battleship Gun Splash](https://www.pond5.com/sound-effect/79310877/battleship-gun-blast-1.html)

[Error sound](http://soundbible.com/172-Computer-Error.html)

[Hitting Sound](https://www.audioblocks.com/stock-audio/explosion-heavy-101018.html)

[Victory Sound](https://www.audioblocks.com/stock-audio/winning-brass-fanfare.html)

[Sinking sound](https://elements.envato.com/sinking-ship-MNLP74H)

MUSIC

Menu music: this is the background music played when players on the main menu.

Game music: this the music played when players playing the game.


## Functional Issues

* When Players place the ships, the ships are not placed on the clicked tile. it is placed below the clicked tile. (fixed)
* There is an issue about the rotation for the ships. (fixed)
* high scores don't save. high scores reset when the game is closed. (fixed)
* the victory/defeat screen sometimes don't appear correctly. 
## Useful tools
### Tools that can be used
* **CodeConverter**: a visual studio extension that converts code from VB.NET to C# and vice versa. GitHub [Link](https://github.com/icsharpcode/CodeConverter)
* **Developerfusion**: an online converter. [Link](https://www.developerfusion.com/tools/convert/vb-to-csharp/)
* **ISharpCode Converter**: an online converter. [Link](https://codeconverter.icsharpcode.net/)
* **CodeTranslator**: an online converter. [Link](https://www.carlosag.net/tools/codetranslator/)

## Files Description
### Source codes
The **source codes** are in **src** folder
Here are the files' name and description
* DeploymentController.vb

_Description_: The DeploymentController controls the players' actions during the deployment phase.

* DiscoveryController.vb

_Description_: The battle phase is handled by the DiscoveryController. it handles input during the discovery phase of the game.
* EndingGameController.vb

_Description_: The EndingGameController is responsible for managing the interactions at the end of a game. Draw the end of the game screen, shows the win/lose state
* GameController.vb

_Description_: The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
* GameLogic.vb

_Description_: GameLogic is responsible for loading resources and running the game.

* GameResources.vb

_Description_: Gets a Font Loaded in the Resources

Gets an image loaded in the Resources

Gets a sound loaded in the Resources

Gets the music loaded in the Resources

The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

* GameState.vb

_Description_: The GameStates represent the state of the Battleships gameplay. This is used to control the actions and view displayed to the player.

* HighScoreController.vb

_Description_: Controls displaying and collecting high score data.

* UtilityFunctions.vb

_Description_: This includes a number of utility methods for drawing and interacting with the Mouse.

### Model 
There's a folder **Model** in the **src** folder
Code in **Model** folder
* AIHardPlayer.vb

 _Description_: AIHardPlayer is a type of player. This AI will know directions of ships. When it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. If the Ship is not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

* AIMediumPlayer.vb

_Description_: The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship. Similar to AI hard player but this AI is not as "smart" as AI hard player.

* AIOption.vb

_Description_: enumeration for different AI levels.

* AIPlayer.vb

_Description_: The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles. AI player is not as "smart" as AI medium player.

* AttackResult.vb

_Description_: AttackResult gives the result after a shot has been made.

* BattleShipsGame.vb

_Description_: The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

* Direction.vb

_Description_: The direction the ship can be oriented. enumeration for the direction.

* ISeaGrid.vb

_Description_: The ISeaGrid defines the read-only interface of a Grid. This allows each player to see and attack their opponent's grid. 

* Player.vb

_Description_: Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

* ResultOfAttack.vb

_Description_: The result of an attack.

* SeaGrid.vb

_Description_: The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdapter.vb

_Description_: The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

* Ship.vb

_Description_: A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It is able to add tiles remove hits taken and if it's deployed and destroyed.

* ShipName.vb

_Description_: The names of all of the ships in the game

* Tile.vb

_Description_: Tile knows its location on the grid, if it is a ship and if it has been shot before

* TileView.vb

_Description_: The values that are visible for a given tile.

* MenuController.vb

_Description_: The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, the game menu and the settings menu.

### This is in the Resources folder

### Resources file

* animations

_Description_: contain files that draw the splash screen and startup of the game.
* bundles

_Description_: contain files for images, sound, and text dialog.
* fonts
 
_Description_: contain fonts used in the game.
* Font folder

_Description_: This folder contains the font of the game.

* Images folder

_Description_: This folder contains all the images of the battleship game.

* Panels folder

_Description_: This folder contains the FileDialog of the battleship game.

## Extended Features 

Possible extended features 
* add cheat code for the player (Vincent)
* users will get maximum score if users save their name as "Phu" after winning (Tien)
* player can enter a unique name when the player wins (Thanh)
* player gain point when they a target, the point will be displayed (Reangsy) (Not applicable)
* a back button is added in the deployment (Reangsy)

## Unit Testing

### **AttackResult.cs**

* ShipPropertyFunction (validated)
* ToStringFunction     (validated)

### **Ship.cs**

* AddTileFunction       (validated)
* RemoveTileFunction    (validated)
* HitFunction           (validated)

### **Tile.cs**

* ClearShipFunction     (validated)

### **BattleShipGame.cs**

* AdddeployedplayerFunction (validated)

### **SeaGrid.cs**

* AlldeployedProperty   (validated)

Updated: 10/10/2019
