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