# pinball-machine-controller
Programmed an ATmega64 microcontroller using AVR assembly to emulate a pinball machine!
An overview video is uploaded to this repository as well. Code cannot be uploaded as this is a recurring project for EE/CS 10b.

The system is a Pinball Machine with 40 total sensors (34 used) around the playing to detect ball and user input, 4 7-segment LEDs to display text and scores, a speaker to generate sound, and a serial EEPROM to store high scores. Before the game is started, the 7-segment LEDs display the highest recorded score and the words “HI SCORE”. Once the game is started, the displayed scores are set to zero. The score for the current player is increased by set amounts when the sensors are triggered by the ball. Triggering sensors can also have special bonus functions. There are also 128 individual LED lights on the playing field and backbox (60 are used), some of which are turned on by certain sensors. The system supports single player and “multiplayer” modes, with the maximum number of players being 4. Music is played throughout the game.

The program cannot be exited. In the event of a power failure, the system will return to its idle (no game in progress) state.
