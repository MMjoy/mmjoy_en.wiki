![Connection examples](https://github.com/MMjoy/mmjoy_en/blob/master/img/full-37484-85623-pins_common.png?raw=true)
##Connecting axis
Connection of ais is fairly straightforward: two pins of potentiometer/sensor are connected to power and ground, and center pin goes to Axis pin on the board (see [board pinouts](https://github.com/MMjoy/mmjoy_en/wiki/Controllers-(compatible-base-boards)))

##Button matrix
To increase the number of buttons that can be connected to MMjoy, you can use button matrix, as in MMjoy predecessors MJoy8 and MJoy16:

![connection example](https://github.com/MMjoy/mmjoy_en/blob/master/img/full-37484-85093-pins_commonsamples.png?raw=true)

Each button in matrix has its own ROW:COLUMN address. To avoid ghost button presses you have to use diodes (e.g. 1N4148) after each button. You have to place it so that the line on the diode is aligned closer to buttons row wire.

MMJoy2 supports matrix of different sizes up to 8 by 8 buttons (e.g. 1 by 8 will work). Matrix size is chosen in JoySetup.exe configuration program.

##Connecting switches
 

##Buttons and switches variations
Some buttons may have more than two pins. Three pin buttons one central pin and two position indicators (one for on, one for off). 4-pin buttons have their pins connected in pairs.