### General bugs:
1. SwinGameSDK is not installed.<br/>
Fix: Install SwinGameSDK.

### AIHardPlayer.cs:
1. Location class could not be found.<br/>
Fix: Create Location class.

2. Namespace Stack<> and List<> could not be found.<br/>
Fix: Add in System.Collections.Generic.

3. SamRow() and SameColumn() methods do not returns a boolean value.<br/>
Fix: Return true if source shot and shootat are on the same row.

4. base() keyword error.<br/>
Fix: Create a constructor for AIHardPlayer class.

5. GenerateCoords() and ProcessShot() cannot be overwritten.<br/>
Fix: Implement inheritance from AIPlayer parent class to the AIHardPlayer.

6. EnemyGrid is not defined.<br/>
Fix: Instantiate a SeaGrid Object as EnemyGrid before using it.

7. row and column parameters are passed with value.<br/>
Fix: Pass the parameters with reference by appending ‘ref’ keyword before it.

8. _Random is not defined.<br/>
Fix: Instantiate a Random object named as _Random.

### AIMediumPlayer.cs:
1. Namespace Stack<> could not be found.<br/>
Fix: Add in System.Collections.Generic.

2. base() keyword error.<br/>
Fix: Create a constructor for AIMediumPlayer class.

3. GenerateCoords() and ProcessShot() cannot be overwritten.<br/>
Fix: Implement inheritance from AIPlayer parent class to the AIMediumPlayer.

4. EnemyGrid is not defined.<br/>
Fix: Instantiate a SeaGrid Object as EnemyGrid before using it.

5. row and column parameters are passed with value.<br/>
Fix: Pass the parameters with reference by appending ‘ref’ keyword before it.

6. Location class could not be found.<br/>
Fix: Create Location class.

7. _Random is not defined.<br/>
Fix: Instantiate a Random object named as _Random.

8. EnemyGrid is not defined.<br/>
Fix: Instantiate a SeaGrid Object as EnemyGrid before using it.

### AIPlayer.cs:
1. No implementation of methods.<br/>
Fix: Implements GenerateCoords() and ProcessShot() to be used by children classes.

### BattleShipsGame.cs:
1. _players() method is undefined.<br/>
Fix: Create a _players method.

### DeploymentController.cs:
1. Direction type and ShipName type could not be found.<br/>
Fix: Add battleship namespace at the top so that the class can have access to them.

2. AddNewState() does not existed in the current context.<br/>
Fix: The method should be called from GameController.

3. Object reference is required for _currentDirection.<br/>
Fix: declare _currentDirection as static variable.

4. HumanPlayer does not exist in the current context.<br/>
Fix: instantiate a Player object called HumanPlayer as static.

5. EndDeployment does not existed in the current context.<br/>
Fix: Append GameController before the method.

6. Convert does not existed in the current context.<br/>
Fix: Add using System at the top.

7. Enum does not existed in the current context.<br/>
Fix: add using system at the top of the code.

8. Int does not existed in the current context.<br/>
Fix: Change Int(sn) to Convert.toInt32(sn).

### EndingGameController.cs:
1. ReadHighScore() does not exist in the current context.<br/>
Fix: Call the ReadHighScore() fro the HighScoreController class;

2. EndCurrentState() does not exist in the current context.<br/>
Fix: Append GameController before the method.

### GameController.cs:
1. BattleShipsGame, Player, AIPlayer, AIOption does not exist in the current context.<br/>
Fix: Add using Battleship; at the top.

2. Namespace name Stack<> could not be found.<br/>
Fix: Add in System.Collections.Generic; at the top of the code.

3. An object reference is required for _human.<br/>
Fix: Declare Player type before creating _human.

### GameLogic.cs:
1. The name ‘FreeResources’ does not exist in the current context.<br/>
Fix: Call FreeResources() from GameResouces class.

### GameResources.cs:
1. Bug: SwinGameSDK is not installed.<br/>
Fix: Install SwinGameSDK.


### HighScoreController:
1. The type or namespace name ‘List<>’ could not be found.<br/>
Fix: include using ‘System.Collections.Generic’; to the top of the class.

2. The name ‘Convert’ does not exist in the current context.<br/>
Fix: include using System; to the top;

3. EndCurrentState does not exist in the current context.<br/>
Fix: EndCurrentState() should be called from GameController.

### ISeaGrid.cs:
1. ISeaFrid.Width must have at least one accessor.<br/>
Fix: add get into Width;

2. Lack of readonly Height and readonly ShipKilled.<br/>
Fix: create getter for Height and ShipKilled property.

### MenuController.cs
1. EndCurrentState, StartGame, AddNewState, SetDifficulty does not exist in the current context.<br/>
Fix: Append GameController to them.

2. AIOption does not exist in the current context.<br/>
Fix: add using Battleship; at the top.

### Player.cs:
1. Namespace Dictionary<> could not be found.<br/>
Fix: add using System.Collections.Generic; at the top.

2. An object of a type convertible to ‘bool’ is required for IsDestroyed.<br/>
Fix: Return a Boolean value based on condition.

3. The ‘name’ does not exist in the current context.<br/>
Fix: Instantiate name variable with ShipName type before using it.

4. Namespace name ‘List<>’ could not be found.<br/>
Fix: Add using System.Collections.Generic; before the class.

### SeaGrid.cs:
1. The type or namespace name ‘Dictionary<>’ could not be found.<br/>
Fix: add using System.Collections.Generic; at the top;

### SeaGridAdapter.cs:
1. Namespace name ‘List<>’ could not be found.<br/>
Fix: Add using System.Collections.Generic; before the class.

2. ‘SeaGridAdapter’ does not implement member ‘ISeaGrid.Width’.<br/>
Fix: Implement the ISeaGrid.Width in the class.

### Ship.cs:
1. Namespace name ‘List<>’ could not be found.<br/>
Fix: added using System.Collections.Generic; to the top.

2. An object of a type convertible to ‘bool’ is required for IsDestroyed.<br/>
Fix: check the condition and return a Boolean value accordingly.

### Tile.cs:
1. Cannot implicitly covert type ‘Battleship.Ship’ to ‘bool’.<br/>
Fix: change value to value != null;

