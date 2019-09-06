# Main Files


* DeploymentController.vb

This file is responsible for controlling the phase where players place their ships. 

**NOTE: there are quite a few functional looking lines of code commented out, maybe a cause for further investigation.**
**This also includes a random placement function.**

* DiscoveryController.vb

This file handles the 'battle phase'.
This includes the mouse clicks for selecting tiles to attack, opening the game menu and drawing the game during the attack phase.

* EndingGameController.vb

This file is responsible for managing the interactions at the end of the game.
This only contains two methods, one for drawing the screen that summarizes the game, and one just takes any further input from the player and moves to the highscore screen.

* GameController.vb

The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game. In other words is tracks making a new game, the attack choices, the user input for ship placement, drawing to the screen, and handling of which state the game is in.

* GameLogic.vb

The GameLogic opens a graphics window at 800 by 600 pixels, loads file resources (sound, graphics, etc.), plays music called "background", and then starts the game loop.

The game loop gets user input and draws to the screen until the user either closes the window or the user quits via the menus

The music is then stopped and all files are freed from memory.

* GameResources.vb

The GameResources file uses the SwinGame SDK.

GameResources is responsible for loading fonts, loading images (backgrounds, deployment buttons, ships, explosions), loading sounds, and loading music. The file then defines functions to return said resources.

The file is also used display a loading screen, a game intro screen, show generic messages, and end a loading screen.

The file has functions regarding font loading, sound loading, and freeing resources from memory.

* GameState.vb

This file is one enumerated list with various game states.

* HighScoreController.vb

This file uses the SwinGame SDK.

This file controls displaying and collecting high score data, loads the scores from the highscores.txt text file, saves scores, draws the high scores to the screen, handles top score screen user input, and reads the player's name.

* MenuController.vb

Uses the SwinGame SDK

This file draws the menus and gets player interaction with the menus. The file creates the structure of the menus (via constants), has calls for different menu handling functions (main, setup, etc.), draws the main menu to the screen, draws the game menu, draws the settings menu, draws top-level menu buttons, draws menus at specific levels, determines if the mouse is over menu buttons, and gets click inputs.

* UtilityFunctions.vb

Processes mouse input, draws various areas on the screen, draws the ships, draws messages, draws the background, and adds visual effects and animations.

# Model Folder (can be seen as a game assets folder)
* AIHardPlayer.vb

This file controls the game logic for playing against a hard opponent. This includes some of the strategies mentioned in the gameplay section of this wiki. It will search around confirmed hits until it has sunken the ship originally hit.
The logic of how it does this is quite well recorded, but also fairly comlicated (as you might expect from the hard AI)

* AIMediumPlayer.vb

This file controls the medium computer opponent. It is basically a very slimmed down version of the hard player.
This only records when it has hit the player then tries to sink that ship. (does not account for the 'advanced strategy mentioned in the Gameplay page of this wiki).

* AIOptions.vb

This file enumerates the three different AI difficulty options, and describes their strategies (in short)


* AIPlayer.vb

This is the base file for the AI players (both Medium and Hard inherit from this file for basic functionally).
It can randomly deploy ships, and randomly target coordinates.

* AttackResult.vb

As the name suggests, this file will return when asked, if a certain shot has hit a ship or not. If it is a hit it will record what ship has been hit.

* BattleShipsGame.vb

This file is essentially a game logic controller that handles the turn changeover, adding the players to the game, and checking to see if players are destroyed.

* Direction.vb

This is a (possibly redundant) enumeration file that defines the two directions ships can be placed. Left-Right and Up-Down.

* ISeaGrid.vb

This is an interface file that allows the players to interact and shoot each others grids.

* Player.vb

This file handles the details regarding a player, like collecting a grid for them and taking the input to use a shot data.

* ResultOfAttack.vb

This file enumerates the possible shot options. Hit, Miss, Destroyed, ShotAlready and Gameover.

* SeaGrid.vb

As the name suggests this is the grid that players fire at and place their fleet on.

* SeaGridAdapter.vb

Redraws the grid with updated graphics as the ships are placed.

* Ship.vb

This file collects the data contained to describe a ship, including name, size, position, hits and direction.

* ShipName.vb

This file is one enumerated list for ship names with associated values: None = 0, Tug = 1, Submarine = 2, Destroyer = 3, Battleship = 4, and AircraftCarrier = 5.

* Title.vb

This file stores the tile class which defines what properties each title can possess.

* TitleView.vb

The file is one enumerated list of different visible elements per tile.