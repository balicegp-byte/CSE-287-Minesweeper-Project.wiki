## Description
The project that we made was the game Minesweeper. Minesweeper has many variables and elements, including graphics, game logic, user input, mine and flag placement, and more. 

One of these problems includes implementing a 2D grid of cells, each potentially containing a mine, and making sure that each cell can be revealed, flagged, or stay hidden based on the user's input. Another difficulty is managing the game states and rules. Our design functions in a way that mines are only placed after a user's first selection, each cell displays the correct color corresponding to the number of bombs around that cell, and the game ends when a player selects a bomb tile (lose) or only bomb tiles are remaining (win). Also, the challenge of real-time visual rendering, meaning instead of drawing the grid a single time, the grid constantly updates and changes based on the user's inputs. Lastly, player interactions include buttons for movement to change cells, switches to enable debugging methods, switches to change from revealing a tile or placing a flag on a tile, and resetting the game.

Overall, designing Minesweeper contains many challenges in state management, graphics, memory, and user interaction.

## Background
Minesweeper itself is a grid-based game where each cell may contain a mine, a color representing the number of how many mines are surrounding it, or a blank tile indicating no mines are around that tile.

We achieved this through registers, combinational logic, bit arrays, and synchronous processes. We used finite-state-machines (FSMs) to control the slow and transitions between states of our game, such as placing mines, placing flags, running gameplay, and ending the game. Our game also relies on storing three grids: where mines are, what cells are revealed, and flagged cells. This is completed through using memory in our FPGA. Finally, the game must be displayed visually so the user can see what they're doing. To do this, we used pixel-based graphics and VGA. Our FPGA using VGA generates precise timing signals and determines the correct color for every pixel. We did this by converting pixel coordinates into cell indices, gridlines, a cursor cell, color-coordinated number cells, and mine cells in real time.

Altogether understanding the concepts of FSMs, memory structures, VGA rendering, and mapping allowed us to build Minesweeper.