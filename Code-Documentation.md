# Battleship Code Documentation

In this program, all the necessary entity that played a role in the game is placed inside the <b>Model</b> folder. While for most of the interactions logics between each of the models, will be written in the <b>src</b> folder, which is one file higher than Model folder.
## Inside src Folder: 
### 1.	DeploymentController.cs
DeploymentController will be responsible in controls the players action in deployment state. When player click escape, it will move player menu. During the deployment state, the player can adjust the direction of the ship using up, down, left, right key. Player can select which ship can be placed using left mouse click. Next, player can deploy the ship on the grid by clicking any tile that is free and can fit the current selected ship. 
### 2.	DiscoveryController.cs
This file is mainly handling the battle phase system of this game. The player can attack a location if mouse click a location. 
### 3.	EndingGameController.cs
This file is responsible for the ending game screen, showing the win / lose state, then direct player to the high score state.
### 4.	GameController.cs
This file is responsible for starting the game, create player and AI opponent objects, ending the game, managing the grid and make changes accordingly, displaying which turn it is at the moment, handling the user input during the state of the game. It will also display necessary graphic and create sounds such as when the player hit or miss2.
### 5.	GameLogic.cs
Responsible in starting the graphic window, and then start game looping until a close is requested.
### 6.	GameResources.cs
This file is responsible for storing, creating and freeing the game resources such as image and sounds.
### 7.	GameState.cs
This file is the enumeration file that contains ViewingMainMenu, ViewingGameMenu, ViewingHighScores, AlteringSettings, Deploying, Discovering, EndingGame, Quitting.
### 8.	HighScoreController.cs
This file is responsible for loading the stores from file and display it on the screen. Other than that, it also saves high scores into the particular file. The logic behind calculating and comparing the high scores is also done here.
### 9.	MenuController.cs
Handling the drawing and user interactions from the menus in the game. Direct user to the state where selected option stated.
### 10.	UtilityFunctions.cs
UtilityFunctions helps encapsulate necessary functions into lesser amount of methods to be used in the program.
## Inside Model Folder
### 1.	AIHardPlayer.cs
AIHardPlayer inherits the AIPlayer. It contains the declaration of Target class, which can be used to find the source of a shot target. The difference between AIHardPlayer and AIMedium player is that it will know the directions of ships once it found 2 of the ship tiles. It will try to hit the tiles around the tiles that have been hit. Else, it will do what the AIMediumPlayer is capable of. 
### 2.	AIMediumPlayer.cs
AIMediumPlayer class inherits AIPlayer class. It will generate random coordinates and then shoot at the coordinates. It will try to track and destroy the ship that has just been hit.
### 3.	AIOption.cs
This file contains the enumeration of AIOption, which are Easy, Medium, Hard.
### 4.	AIPlayer.cs
AIPlayer inherits Player class. It contains a class named Location which consists of two private fields, which are _Row and _Column. It can generate coordinates, process the shots that it made and attempt an attack. It has a features of simulating thinking time.
### 5.	AttackResult.cs
AttackResult will be responsible for the gives result after a shot has been made.
### 6.	BattleShipsGame.cs
BattleShipsGame will add two players into the game and make sure the players ships are all deployed before the game.
### 7.	Direction.cs
Direction is an enumeration file that contains LeftRight, UpDown.
### 8.	ISeaGrid.cs
ISeaGrid is a read-only interface of a Grid. It allows each player to see and attack their opponents grid.
### 9.	Player.cs
Player class has implements the IEnumerable<Ship>. Player class contains fields such as ships, playerGrid, enemyGrid, shots, hits, misses, and game. It has getters and setter. It contains a ship enumerator to enumerate over the ships the player has. Player class can attack, shoot, and choose to deploy its ship randomly on the sea grid. 
### 10.	ResultOfAttack.cs
ResultOfAttack is an enumeration file that contains Hit, Miss, Destroyed, ShotAlready, GameOver.
### 11.	SeaGrid.cs
SeaGrid class is the grid which the ships are being deployed on. It has width and height, information regarding the ships on top of the grid, and record the ships killed. It allows the ships to be placed on the sea grid, add ship on the sea grid, and make respond to any hit event occur on the sea grid.
### 12.	SeaGridAdapter.cs
SeaGridAdapter implements ISeaGrid class. This class allow changes the view into a sea tile instead of a ship tile.
### 13.	Ship.cs
This file contains the Ship class declaration and implementation. Ship classes contains some fields for storing some ship information such as ship name, size of ship, hits taken, list of tiles, position (row and col), and the direction it is pointing at. It has getters and setter. It can add tile, remove tile, make appropriate respond when being hit, and be recorded whether it is deployed or not.
### 14.	ShipName.cs
This file contains the enumeration of the ship name reference by value 0 to 5, which represent None, Tug, Submarine, Destroyer, Battleship, AircraftCarrier respectively.
### 15.	Tile.cs
Tile class contains the information such as row value, column value, ship on its tile, and whether that tile has been shot. It can interact with the ship on its tile by determining whether the tile itself is being shoot at, and make appropriate respond according to the results.
### 16.	TileView.cs
This file contains the enumeration of the TileView, which are Sea, Miss, Ship, Hit.



