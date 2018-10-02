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
