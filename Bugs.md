### General bugs:
1. SwinGameSDK is not installed.<br/>
Fix: Install SwinGameSDK.

### AIHardPlayer.cs:
1. Location class could not be found.<br/>
Fix: Create Location class.

2. Namespace Stack<> and List<> could not be found.
Fix: Add in System.Collections.Generic.

3. SamRow() and SameColumn() methods do not returns a boolean value.
Fix: Return true if source shot and shootat are on the same row.

4. base() keyword error
Fix: Create a constructor for AIHardPlayer class.

5. GenerateCoords() and ProcessShot() cannot be overwritten.
Fix: Implement inheritance from AIPlayer parent class to the AIHardPlayer.

6. EnemyGrid is not defined.
Fix: Instantiate a SeaGrid Object as EnemyGrid before using it.

7. row and column parameters are passed with value.
Fix: Pass the parameters with reference by appending ‘ref’ keyword before it.

8. _Random is not defined.
Fix: Instantiate a Random object named as _Random.

### AIMediumPlayer.cs:
1. Namespace Stack<> could not be found.
Fix: Add in System.Collections.Generic.

2. base() keyword error
Fix: Create a constructor for AIMediumPlayer class.

3. GenerateCoords() and ProcessShot() cannot be overwritten.
Fix: Implement inheritance from AIPlayer parent class to the AIMediumPlayer.

4. EnemyGrid is not defined.
Fix: Instantiate a SeaGrid Object as EnemyGrid before using it.

5. row and column parameters are passed with value.
Fix: Pass the parameters with reference by appending ‘ref’ keyword before it.

6. Location class could not be found.
Fix: Create Location class.

7. _Random is not defined.
Fix: Instantiate a Random object named as _Random.

8. EnemyGrid is not defined.
Fix: Instantiate a SeaGrid Object as EnemyGrid before using it.

### AIPlayer.cs:
1. No implementation of methods.
Fix: Implements GenerateCoords() and ProcessShot() to be used by children classes.
