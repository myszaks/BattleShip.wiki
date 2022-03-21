# Board.cs
`Board` class members
* `Name` - string name of the board.
* `isShip` - two dimensional array of boolean values creating a board.
* `sunkCount` - integer counting the number of sunken ships of a board.
* `Ships` - list of ship, containing all information about ships.

`Ship` class members
* `Name` - string name of the ship.
* `Size` - integer size of the ship.
* `Placed` - boolean value determining if ship was placed on the board or not.
* `Direction` - enumerated orientation of the ship on board.
* `Sunk` - boolean value if the ship has sunk or not.
* `Hit` - integer to compare with ships size, to determine if ship sunk.
* `Coords` - list of coord, containing all information about coordinates of every point of the ship.
* `Colour` - brush value of ships colour.

`Coord` class members
* `X` - integer for X coordinate of ships point.
* `Y` - integer for Y coordinate of ships point.
* `isHit` - boolean value if the coordinate was hit or not.

`Direction` enum members
* `Horizontal` - enum value for horizontal orientati on.
* `Vertical` - enum value for vertical orientation.

# Placement.cs
`Placement` class members
* `random` - random value used to generate X and Y coordinates, as well as a direction of the ship on board.
* `Placements(List<Board> boards)` method - generates random coordinates and direction for every ship on `List<Board> boards`.

# MainWindow.cs
* `MainWindow` class members
* `ShipPlacement` - instance of Placement class.
* `winner` - string with winners name.
* `playerHasHitOpponent` - boolean value if player hit opponents ship and can shoot again.
* `placementDone` - boolean value if ships have been placed on board.
* `battleInProgress` - boolean value if battle is currently in progress.
* `timer` - timer to shoot each shot every given time.
* `Boards` - list of board with both boards.
* `players` - list of integer arrays holding previous shots for each player.
* `DrawClick` method - draws ships on both boards as colored circles.
* `SeaBattleClick` method - generates shots for player and checks for hit or misses. Draws hit/miss markers on boards. Announces possible winner.
* `ResetClick` method - `Reset` button control method.
* `Reset` method - resets boards for next game. Clears boards of ships, resets boolean values of ships.
* `Window_MouseLeftButtonDown` method - eneables window to be dragged with left mouse button hold.
* `QuitClick` method - exits the application.