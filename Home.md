Welcome to the ECE287_FinalProject_Race wiki!


-Problem-

This project was a task for creating program in Verilog using the accumulated knowledge from the fall semester of ECE 287 at Miami University with Dr. Peter Jamieson. The project begin as trying to make a brick breaker game using a DE2-115 FPGA board. The initial issues were figuring out how to use the VGA port on the board as to get images displayed to an external monitor, then creating images and color, movement physics, and collision. Through this process we found that a brick breaker didn't seem nearly as unique and decided to take our code and implement it into a new game design with 2 players, which adds the issue of how to control multiple players that is functional and intuitive for players. 


-Previous Knowledge-

Our knowledge so far brings us up to a basic finite state machine with knowledge of how to work with a seven segment display, no previous knowledge was given regarding VGA code or how to utilize the port so research was required. 


-Previously Utilized Code-

Classmate Obed Amaning-Yeboah found code for a brick breaker project that already had a working VGA controller in Verilog. The initial limitations of the project were 1 bit of data for the Red, Green , and Blue colors each. Limiting the color range to a 3 bit data range of only 8 unique colors. The other limitation was a display of 160x120 pixels. But the code had some basic collision detection code as well as movement for a player, ball, and creating shapes and images with updating dating and removing old data code. 

-Project Overview- 

The project evolved from a brick breaker in order to demonstrate a higher understanding of the code and project. The end result is a 2 player game that is a race to a small ball in order to trigger the next state. The first level is the only working level, but the level is in a display of 320x240 pixels with a color data stored in a 24-bit value, giving 8 bits of color to the Red range, Green range, and Blue range. The initial level teleports players back to a predetermined position if they make contact with an obstacle. The green player has a more fluid movement controls so it has tighter jumps and more jumps then the blue player who is controlled by a keyboard connected to the PS2 controller port on the board. The controller is currently only able to recognize a single button press at a time and holds the data for the button pressed even after release. So the once moving the blue player can't stop until another button is pressed and is limited to 1 unique press at a time while the green player can press all 3 control buttons at the same time without failure. 

-Player Controls- 

Green Player: The green player is controlled with the push buttons found on the DE2-115 board, with KEY3 mapped to "Jump", KEY2 to moving left, and KEY1 mapped to moving right. The issue with the buttons is that KEY0 is mapped to the reset switch for the game, accidently pushing this will trigger the game to restart back at initial starting position for level 1. 

Blue Player: The blue player is controlled by the inputs from a keyboard sending data through the PS2 port on the DE2-115 board. The keyboard module limits the inputs to a single key at a time that is essentially pressed indefinitely. The "W" key is mapped to Jump, "A" to move left, and "D" to move right. The keyboard module is prone to desyncing, causing a linear bit shift which is currently only able to recover from through a complete reboot of the board itself. If a linear bit shift occurs the key presses will become unrecognizable and the blue player will not be able to move. 


-Classmates Help- 

This project was the work of not only myself and my partner but also the help of our classmates. As stated above, Obed did the research to find a VGA code that we could use. Other classmates that helped were as include: 

Obed, Jared, and Reid: [https://github.com/ReidTHolskey/final_project/wiki](https://github.com/ReidTHolskey/final_project/wiki)

Rob Lytton & Erik Johnson: Created and explained how to utilize the PS2 port in order to use a keyboard in this project. 

Sonny Grooms: Helped with debugging and creating the jump function for the players. 

Isaac Budde & Alyssa Winn: Unused LCD module code that is commented away in the code. 




