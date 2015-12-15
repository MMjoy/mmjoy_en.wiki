[A button or a switch](https://en.wikipedia.org/wiki/Switch) sends the signal by creating a link between two pins, letting the power flow through it.
An [encoder](https://en.wikipedia.org/wiki/Rotary_encoder) is a rotary switch that returns discrete values to the board.
An axis input can be received from either a [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) or digital sensor.

![Connection examples](https://github.com/MMjoy/mmjoy_en/blob/master/img/full-37484-85623-pins_common.png?raw=true)

#Connecting axis
Connection of axis is fairly straightforward: two pins of potentiometer/sensor are connected to power and ground, and center pin goes to Axis pin on the board (see [board pinouts](https://github.com/MMjoy/mmjoy_en/wiki/Controllers-(compatible-base-boards)))


#Connecting buttons
##Single button connection
Buttons and switches have at least 2 contacts and thus require 2 pins. They will send the signal by connecting them. Any board pin, except for the service ones (Reset/GND/VCC/AREF), can be used for a button

The connection of button to your board is fairly simple:
![One button connection](https://github.com/MMjoy/mmjoy_en/blob/master/img/Buttons%20and%20axis/Button_02.png?raw=true)

##Button matrix
To increase the number of buttons that can be connected to MMjoy, you can use button matrix, as in MMjoy predecessors MJoy8 and MJoy16:

![connection example](https://github.com/MMjoy/mmjoy_en/blob/master/img/full-37484-85093-pins_commonsamples.png?raw=true)

Each button in matrix has its own ROW:COLUMN address. To avoid ghost button presses you have to use diodes (e.g. 1N4148) after each button. You have to place it so that the line on the diode is aligned closer to buttons row wire.

MMJoy2 supports matrix of different sizes up to 10 by 10 buttons (e.g. 1 by 10 will work). Matrix size is chosen in JoySetup.exe configuration program.

You can read more on button matrices here: http://pcbheaven.com/wikipages/How_Key_Matrices_Works/


##Buttons and switches variations
Some buttons may have more than two pins. Three pin buttons one central pin and two position indicators (one for on, one for off). 4-pin buttons have their pins connected in pairs (effectively, two buttons actuated by one press simultaneously).