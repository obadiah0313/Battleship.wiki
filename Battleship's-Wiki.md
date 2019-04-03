# Team and Title Details

### Tutorial Group 1 Team 5

Obadiah Hii Neng Cherng - 101219548

Low Lik Chan - 101219535

Albert Tiong Chee Wang - 101219522

Title: Battleship

# Overview of the gameplay

### Description
The game is played on four grids, two for each player. The grids are typically square – usually 10×10 – and the individual squares in the grid are identified by letter and number. On one grid the player arranges ships and records the shots by the opponent. On the other grid the player records their own shots.

Before play begins, each player secretly arranges their ships on their primary grid. Each ship occupies a number of consecutive squares on the grid, arranged either horizontally or vertically. The number of squares for each ship is determined by the type of the ship. The ships cannot overlap. The types and numbers of ships allowed are the same for each player. These may vary depending on the rules.

After the ships have been positioned, the game proceeds in a series of rounds. In each round, each player takes a turn to announce a target square in the opponent's grid which is to be shot at. The opponent announces whether or not the square is occupied by a ship, and if it is a "miss", the opponent player marks their primary grid with a white peg; if a "hit" they mark this on their own primary grid with a red peg. The attacking player notes the hit or miss on their own "tracking" grid with the appropriate color peg (red for "hit", white for "miss"), in order to build up a picture of the opponent's fleet.

When all of the squares of a ship have been hit, the ship's owner announce the sinking of either the Carrier, the Cruiser, the Submarine, the Destroyer, or the titular Battleship. If all of a player's ships have been sunk, the game is over and their opponent wins.

### Platform Capabilities
Windows, Mac, iOS, Android

# Game screens and flow

A splash screen will start the game and followed up by a main menu. Main menu including buttons for Play, High Score, Settings and other.

![](https://github.com/obadiah0313/Battleship/blob/master/Capture.PNG)

# User Interface

![](http://www.excelsupersite.com/wp-content/uploads/2017/02/2015-05-04-12_17_38-ESSE0008-BattleShip.xlsx-Excel.png)

The game interface will consist of two 10 by 10 grids, one representing your own ship grid and the other representing your opponent. You can interact with this simple UI by clicking on each square on the opponent's grid in your own turn. Doing so will mark the block or hit or miss based on the opponent's ship layout. The hit will be represented by X and the miss represented by Dot.

### Main menu

The main menu can be clicked on the button to allow the player to start the game or exit the program.

# Gameplay

![](https://dryuc24b85zbr.cloudfront.net/tes/resources/11201936/image?width=500&height=500&version=1453758913420)

### Components

* 2 game units
* 10 plastic ships
* 4 runners of white pegs
* 2 runners of red pegs
* Label sheet

![](http://www.targets.ws/shooting-targets/battleship-target-1.gif)
Each player's fleet contains 5 different ships:

* Carrier (5 holes)
* Battleship (4 holes)
* Cruiser (3 holes)
* Submarine (3 holes)
* Destroyer (2 holes)

### Setup

You and your opponent sit facing each other and neighter can see the other's ocean grid. Place your fleet of 5 ships on the ocean grid.

### Rules for placing ships:

Place each ship in any horizontal or vertical position but not diagonally.
Don't place a ship so that any part of it overlaps letters, numbers, the edge of the grid or another ship.
Don't change the position of any ships once the game has begun
Game Play
Decide who will start. You and your opponent will alternate turns, calling out one shot per turn to try to hit each other's ships. On your turn, pick a target hole and call out its location by letter and number When you call a shot, your opponent must tell you whether your shot is a hit or a miss.

It's a hit! If you call out a shot location that is occupied by a ship on your opponent's ocean grid, your shot is a hit! Your opponent tells you which ship you have hit (cruiser, submarine, battleship, etc...). Record your hit by placing a red peg on your target grid. Your opponent places a red peg in the corresponding hole of the ship on his ocean grid.

It's a miss! If you call out a shot location not occupied by a ship on your opponent's ocean grid, its a miss. Record your miss by placing a white peg in the corresponding target hole on your target grid, so you will remember this location and won't call this shot again.

### Sinking a Ship

Once all the holes in any one ship are filled with red pegs, the ship will sink. The owner of that ship must announce which ship was sunk.

### End of the Game

If you are the first player to sink your opponent's entire fleet of 5 ships, you win the game.

## List of File Description

1. DeploymentController : This file use to handle deployment input and draw deployment. can get ship then mouse click.
2. DiscoveryController : this file use to handle discovery input.
3. EndingGameController : To handle end game input.
4. GameController : use to handle user input
5. GameLogic- Main
6. GameResources : to load and show font , images , sound and music.
7. GameState : use to load and save score.
8. MenuController : handle main menu input.
9. UtilityFunctions : thi file use to fraw the field, background and animation.
10. AIHardPlayer： is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship.
11. AIMediumPlayer： is a type of AIPlayer where it will try and destroy a ship if it has found a ship
12. AIOption ： The different AI levels.
13. AIPlayer ：is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
14. AttackResult： gives the result after a shot has been made.
15. BattleShipsGame： controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game.
16. direction： the ship can be oriented.
17. ISeaGrid:defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
18. player : has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
19. ResultOfAttack： The result of an attack.
20. SeaGrid ：The SeaGrid is the grid upon which the ships are deployed.
21. SeaGridAdapter : allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
22. Ship: all the details about itself.example ,the shipname,size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
23. ShipName :The names of all of the ships in the gam
24. Tile ： knows its location on the grid, if it is a ship and if it has been shot before
25. TileView： The values that are visable for a given tile.

## List of functional issues discovered and documented

1. src/DeploymentController.vb - Deploying a ship on a certain grid needs to be clicked 3 blocks above the said grid.
2. src/model/AIOption.vb - Selecting a different difficulty level makes no difference to the game-play.
3. src/model/AIMediumPlayer.vb - Doesn't work, AI difficulty stays the same as default after selecting.
4. src/model/AIHardPlayer.vb - Doesn't work, same as 3.
5. src/model/Direction.vb - Difficulty with changing ship directions while placing them, and sometimes cannot even change at all.

## List of any files not being used (if any) 

1. src/model/AIHardPlayer.vb - Selecting the hard difficulty does not make the game harder, stays default.
2. src/model/AIMediumPlayer.vb - Selecting the medium difficulty makes no difference to the game-play, same as 1.
3. src/model/AIOption.vb - Since these different difficulties cannot be selected, it makes no difference to the AI gameplay, thus causing this file to be useless.

## Bugs
1. Once you start the game, there are not exit or reset button.
2. Once the AI hit something
3. Cannot place the ship properly.
4. Once we change the location of ship or reset it the game cannot start.
5. Even all our ship had been destroyed, game still continue until the AI destroyed the enemy's Tug.

## Extension Idea
1. Add rotate button while placing ship, like change it from right to top.
2. Add the exit button when they choose the place of the ship. 
3. Add the description to let user know how to play it.
