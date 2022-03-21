# Welcome to the BattleShip wiki!
## Ship placement
**Click `Placement` button to generate randomly placed ships on both boards.**

`Placements()` method takes as parameter list of boards. Each ship on both boards has randomly generated X and Y coordinates, as well as it's orientation making sure that it will fit on the playing board and non of the ships will overlap. After 'Placements()' method generated all of the coordinates for every ship on both boards, `DrawClick() method draws circles for each ship on both boards, grouping circles into one ship using a randomly choosen fill colour.

## Battle
**Click `Battle Start` to start the game.**

`SeaBattleClick()' method firstly checks if ships have been placed on boards and if battle is not currently in progress. If ships were placed and there is no battle, method generates random X and Y coordinates of shot for current player. If shot is not a duplicate of any of the previous ones for current player, method checks if shot hit any of the opponents ships. Hit or miss is marked on the board. If shot hit any of the ships, current player gets another shot, if not it's other players turn. After every hit method checks if all of the opponents ships have been sunk and declares possible winner.

## Additional buttons
### Reset
`Reset` button resets current state of boards, clearing all ships and hit/miss markers.

### Quit
`Quit` button terminates the application.