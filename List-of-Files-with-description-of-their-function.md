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