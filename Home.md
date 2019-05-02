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

![](https://i.pinimg.com/originals/82/75/0a/82750a49e05fb140cbf2b1e5a5a48180.jpg)

![](https://phaser.io/content/news/2018/10/battleships-armada2.png)

### Assets

* Map
* Battleship Images

Each player's fleet contains 5 different ships:

![](http://www.targets.ws/shooting-targets/battleship-target-1.gif)

* Audio:

1. Background Sound

2. Start& Finish& Win& Lose game sound

3. Miss hit & hit-ed sound

4. Ship-destroy's sound

### Setup

You and your opponent sit facing each other and neither can see the other's ocean grid. Place your fleet of 5 ships on the ocean grid.

### Rules for placing ships:

Place each ship in any horizontal or vertical position but not diagonally.
Don't place a ship so that any part of it overlaps letters, numbers, the edge of the grid or another ship.
Don't change the position of any ships once the game has begun
Game Play
Decide who will start. You and your opponent will alternate turns, calling out one shot per turn to try to hit each other's ships. On your turn, pick a target hole and call out its location by letter and number When you call a shot, your opponent must tell you whether your shot is a hit or a miss.

It's a hit! If you call out a shot location that is occupied by a ship on your opponent's ocean grid, your shot is a hit! Your opponent tells you which ship you have hit (cruiser, submarine, battleship, etc...). Record your hit by placing a red peg on your target grid. Your opponent places a red peg in the corresponding hole of the ship on his ocean grid.

It's a miss! If you call out a shot location not occupied by a ship on your opponent's ocean grid, its a miss. Record your miss by placing a white peg in the corresponding target hole on your target grid, so you will remember this location and won't call this shot again.

### Sinking a Ship

When all the holes in any one ship are loaded up with red pegs, the ship will sink. The owner must declare which one of his/her ships was sunk.

### End of the Game

You will win the game if you are the first player to sink your opponent's entire fleet of 5 ships.

## Coding Standards
1. Do use PascalCasing for class names and method names:

2. Do use camelCasing for method arguments and local variables:

3. Use meaningful names for variables.

4. Write only one statement per line.

5. Write only one declaration per line.

6. If continuation lines are not indented automatically, indent them one tab stop (four spaces).

7. Add at least one blank line between method definitions and property definitions.

8. Use parentheses to make clauses in an expression apparent, as shown in the following code.


## List of File Description

1. DeploymentController : This file use to handle deployment input and draw deployment. can get ship then mouse click.
2. DiscoveryController : this file use to handle discovery input.
3. EndingGameController : To handle end game input.
4. GameController : use to handle user input
5. GameLogic : Main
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
4. src/model/AIHardPlayer.vb - Doesn't work, same as the Medium level AI player.
5. src/model/Direction.vb - Hard or fail to change the direction of ships while placing them.

## List of any files not being used (if any) 

1. AIHardPlayer.vb - The difficulty stayed at easy make this file no needed in the program.
2. AIMediumPlayer.vb - The difficulty stayed at easy make this file no needed in the program, same as 1.
3. AIOption.vb - This file is became useless when there is no change of difficulty for the game.

## Bugs
1. Cannot place the ship properly, like player want put the ship at point[2,2] until point[2,5], but when the player click on point[2,2] the ship may on[5,7].
2. Once we change the location of ship or reset the game few time, the game cannot start. It is because the start button missing.
3. Sometime when player click the random button, some ship will not change.
4. Fix the bug different game level easy, medium and hard.
5. Fix the bug the score cannot save into text file.  

## Extension Idea
1. Add the pause button for pause to the main page when they playing the game. 
2. Add the Help button description to let player know how to play it.
3. Add button music ON/OFF.
4. Show down how many enemy's battleship left.
5. Add the button sound when clicked.
6. Add the different game level in player available shot in game play. 
7. 