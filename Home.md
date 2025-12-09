Welcome to the Space-Invaders wiki!

# Project Description
For our final project, we were given the choice to create an open-ended project of our own choosing. Being a fan of classic arcade games, I decided to make a simplified version of Space Invaders. To start the game, flip SW[0] to 1. The game consists of a couple of components. First, there is a light blue square at the bottom of the screen, which is the player. The player has three different inputs controlled by the user. Using KEY[2] the user can make the square move left, using KEY[1] the user can make the square shoot bullets, and using KEY[0] the user can make the square move right. The square does not have the ability to move up or down, keeping it similar to the original game. Second, there are three rows of different colored squares at the top of the screen, which are the aliens. The aliens have no different play functions; they are just different colors to make the game more dynamic. The aliens have a few different functions. They can shoot bullets at the player, move to the right, and reset to the left side of the screen once they hit the right side. Unfortunately, the aliens are unable to move down like in the original game. Third, there are white and purple rectangles, which are the bullets from the player and aliens, respectively. If the player is hit by the alien bullets, then the user loses and the game is over. However, if the player manages to hit all 30 aliens with their bullets, then the user wins and the game is over. The bullets disappear if they reach the other end of the screen without making contact with anything. To reset the game, simply change SW[0] to 0, wait a second, and switch it back to 1.
# Background Information
Even though the project was open-ended ended there were still a few constraints that I had to abide by. These constraints helped shape my thought process throughout the project, which lead to me deciding how I wanted it to be designed. The project had to work with an FPGA board, which in my case was the DE1-SoC board. Also, throughout the semester, we have learned about topics such as finite state machines, combinational logic, and arithmetic operations. Due to this, we had to incorporate these topics into the project. Most purely combinational projects would be considered insufficient.
## Introduction
My game utilized files that were provided by the professor to help us get started with the project (Reference 1). Due to this, I did all of my coding in one of the files labeled vga_driver_to_frame_buf.v because this was the top-level module. Included in this file is all of my code to properly run the game, as well as code that was provided by the professor like variables, instantiations, and the VGA connection.
## Top-Level Module
As previously state, the top-level level module was called vga_driver_to_frame_bug.v and its main job was housing all of my code and tying together all the hardware interfaces. A clock, the key buttons, and the switches were all used as inputs for this module. The LEDRs, HEX displays, and VGA signals were all used as outputs for this module. In terms of instantiation, this module instantiated a debounce module and a VGA driver module. The debounce module helped clean up the inputs in order to prevent the game from misinterpreting multiple presses. The VGA driver module generates the VGA timing signals and allows writing pixel data to a memory buffer that is displayed on the screen.
## Input Handling
This section of the top-level module controls the inputs from the user and allows for the light-blue square at the bottom of the screen to perform its functions. As stated, the player can move left, shoot, and move right using the key buttons. These inputs are active-low meaning when the buttons are pushed a 0 is returned. In order to correctly detect the shooting, a register is used to track the previous state of the shoot button to prevent multiple bullets from being fired. This helps the game look smoother by preventing screen clutter. It also provides move of a challenge to the player by making every shot count.
## VGA Display
In this section, the VGA display is updated in two ways. First, pixel generation using the vga_frame_driver. This module provides the x and y coordinates of the pixel that is currently being drawn. Then, a wire called active_pixels indicates if the pixel is part of the visible screen. The module then writes the color value for each pixel into a memory buffer. Second, drawing the elements in the game. The player, aliens, player bullets, alien bullets, and background are drawn by checking if the current pixel falls within the box of any object. For example, if the current pixel (x, y) is inside the player width ([player_x, player_x + PLAYER_WIDTH]) and player height ([player_y, player_y + PLAYER_HEIGHT]) then the player is drawn. This is different from the "WIN" and "LOSE" screens which are hardcoded rectangles to form letters. The colors used in the VGA are light blue for the player, green for the bottom row of aliens, purple for the middle row of aliens, red for the top row of aliens, white for the player bullets, and magenta for the alien bullets.
## Finite State Machine
The finite state machine consists of 10 states which are responsible for game timings, state transitions, and logic.
### INIT
Init sets up the game by starting the player in the center of the screen at the bottom. It also initializes the aliens in the three rows. Bullets are inactive during this state, and from here the FSM moves to PLAYER_MOVE.
### PLAYER_MOVE
This state gives the player the ability to move. The player can move left or right, and the speed is controlled with a timer called PLAYER_MOVE_THRESHOLD. The player's speed can be adjusted by increasing or decreasing this value. The player is also limited to only moving within the constraints of the screen. Essentially, the player cannot move beyond the screen boundaries. Next, the FSM moves to ALIEN_MOVE.
### ALIEN_MOVE
ALIEN_MOVE gives the aliens the ability to move horizontally to the right. The aliens’ speed is controlled with a timer called move_timer. This keeps the aliens from moving too slow, which would make the game not be challenging, or too fast, which would make the game be too difficult. Also, in this state, the aliens wrap around to the left side of the screen once they hit the right edge of the screen. This allows the game to continue until all aliens are killed or the player is killed. The FSM then moves onto the PLAYER_SHOOT state.
### PLAYER_SHOOT and BULLET_MOVE
I know I said the FSM goes from ALIEN_MOVE to PLAYER_SHOOT, but I am also including BULLET_MOVE in this section because it goes hand-in-hand with PLAYER_SHOOT. Just note that once PLAYER_SHOOT is complete, the following state is BULLET_MOVE. In these sections, the player bullet spawns when KEY[1] is pressed. The bullet moves upward at a set speed using a parameter called STEP_SIZE. Collison detection is performed with the alive aliens in which both the player bullet and the alien are deactivated if a player bullet hits an alien. Following this state is ALIEN_BULLETS.
### ALIEN_BULLETS
In this state, the aliens shoot bullets randomly using a linear feedback shift register for pseudorandom number generation. In a given moment, up to five alien bullets can exist. Alien bullets move downward and deactivate when they hit the bottom of the screen or the player. If the bullet hits a player, game_over is set equal to 1. After this state, the FSM moves to COLLISION.
### COLLISION
Here, the game checks if the player collides with any of the alive alien bullets. If a collision is detected, then the game is over and the player loses. From here, the next state is WIN_CHECK.
### WIN_CHECK
This state checks if all aliens are defeated. If they are, the variable win is set equal to 1, and the FSM moves to DRAW.
### DRAW
In this section, the VGA memory is updated with the current positions of all the objects. The FSM moves back to PLAYER_MOVE after this state.
### ERROR
If the FSM enters an invalid state, LEDR[9] is turned to 1 and lights up.
## End Game
If all aliens are destroyed and the player wins, the screen will change to a blank background with just the word "WIN." If the player is hit by an alien bullet, the screen will change to a blank background with just the word "LOSE."
# Potential Project Improvements
In order to truly match the nostalgic feel of the original Space Invaders, some improvements that can be made to the game are: give the player more than one life, have the aliens move back and forth, have the aliens move downward, increase the number of aliens, and fine-tune the sprites, adding sound, and adding a score display. Fine-tuning the sprites would allow the game to look more finished and professional, but would not add anything extra to it. Every other potential improvement has the chance to elevate the game to a higher level of difficulty for the player. This will also make each time you play the game feel like a unique experience, really giving the game a more dynamic feel.
# Conclusion
This project implements a simplistic version of the classic Space Invaders game using Verilog and VGA output. The implementation of a finite state machine, combinational logic, and arithmetic operations allows this project to be possible. Using the keys on the DE1-SoC, the user must avoid projectiles from three rows of aliens while simultaneously firing back at the aliens. The player loses if the aliens manage to hit them, but the player wins if they manage to defeat all 30 aliens on the screen.
# Project Pictures/Videos
## Game Play Screen
<img width="590" height="407" alt="IMG_8399" src="https://github.com/user-attachments/assets/c6f868b0-4dfa-4dff-8ac7-01d066d7b6b4" />

## Win Screen
<img width="590" height="399" alt="IMG_8400" src="https://github.com/user-attachments/assets/a8335a16-beac-432f-9162-38f1cb8b1dad" />

## Lose Screen
<img width="590" height="388" alt="IMG_8401" src="https://github.com/user-attachments/assets/45af3828-adbf-41a2-a6a9-cd8776e11dec" />

## Videos
* This video features a brief clip of the typical gameplay that users can expect to see. The player moves back and forth, shooting bullets at the moving aliens while avoiding their bullets being shot back. [Shortened Game Play Video](https://youtube.com/shorts/t9wfhKJ7B38)

* This video shows a short clip of what happens when the user wins. The player defeats all aliens, and the screen is cleared with just the word “WIN” present. [Win Scenario Video](https://youtube.com/shorts/eSO-fJbSpOI)

* This video shows a short clip of what happens when the user loses. The player is hit by one of the aliens’ bullets, and the screen is cleared with just the word “LOSE” present. [Lose Scenario Video](https://youtube.com/shorts/uLcwAIIROLc)

* This video showcases the full gameplay that users can expect to see. The player moves, the player shoots, the aliens shoot, and the aliens move. Both the win and lose scenarios are displayed near the end of this clip. [Full Game Play Video](https://youtube.com/shorts/3RELXqaCf6M)

# References
1: All files were provided by Dr. Peter Jamieson in a zip file (VGA_ON_DE1_SOC_2024.zip) on Canvas to assist with the project. Any further references for these files can be accessed using his original files. The vga_driver_to_frame_buf.v file was the only one that was edited to make this project.

2: [FPGA-Space_Invaders](https://github.com/aleksa726/FPGA-Space-Invaders) was analyzed and used to help guide my thought process for approaching the project.

3: [SpaceInvadersFpgaGame](https://github.com/nikkatsa7/SpaceInvadersFpgaGame?tab=readme-ov-file) was analyzed and used to help guide my thought process for approaching the project.

4: [fpga-space-invaders](https://github.com/bhaveshghantiwala/fpga-space-invaders?tab=readme-ov-file#readme) was analyzed and used to help guide my thought process for approaching the project.