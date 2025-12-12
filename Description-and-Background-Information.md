## Description
The project that we made was the game Minesweeper using a 16x16 grid. Minesweeper has many variables and elements, including graphics, game logic, user input, mine and flag placement, and more. The design uses an FPGA for controls and a VGA for graphics. The FPGA includes switches for reset, game start, cursor movement, tile seletion, and flag placement. Upon either hitting a mine and clearing all non-mine tiles, the VGA will flash the apprioate color on screen to signify whether the player has won or lost

Overall, designing Minesweeper contains many challenges in state management, graphics, memory, and user interaction.

## Background
Minesweeper itself is a grid-based game where each cell may contain a mine, a color representing the number of how many mines are surrounding it, or a blank tile indicating no mines are around that tile.

We achieved this through registers, combinational logic, bit arrays, and synchronous processes. We used finite-state-machines (FSMs) to control the slow and transitions between states of our game, such as placing mines, placing flags, running gameplay, and ending the game. Our game also relies on storing three grids: where mines are, what cells are revealed, and flagged cells. This is completed through using memory in our FPGA. Finally, the game must be displayed visually so the user can see what they're doing. To do this, we used pixel-based graphics and VGA. Our FPGA using VGA generates precise timing signals and determines the correct color for every pixel. We did this by converting pixel coordinates into cell indices, gridlines, a cursor cell, color-coordinated number cells, and mine cells in real time.

Altogether understanding the concepts of FSMs, memory structures, VGA rendering, and mapping allowed us to build Minesweeper.

The game is played by user first selecting a home grid in which a 3x3 safe space will be generated. The user must then work their way around board selected safe tiles and avoiding mines. Revealed tiles are different colors and these colors tell the player how many mines are adjacent to that square.