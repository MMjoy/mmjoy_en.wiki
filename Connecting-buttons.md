For the purpose of this document, a button is an OFF-ON switch without position fixation; it sends signal only while you activate and hold it. A  switch is an OFF-ON (or ON-OFF-ON and so forth) switch that is fixated, sending continuous signal.

##Single button connection
Buttons and switches have at least 2 contacts and thus require 2 pins. They will send the signal by connecting them. Any board pin, except for the service ones (Reset/GND/VCC/AREF), can be used for a button

The connection of button to your board is fairly simple:

[one button connection pic]


##Button matrix
To increase the number of buttons that can be connected to MMjoy, you can use button matrix, as in MMjoy predecessors MJoy8 and MJoy16:

[button matrix pic]

Each button in matrix has its own ROW:COLUMN address. To avoid [NEGATIVE EFFECT] you have to use diodes (eg 1N4148) after each button. You have to place it so that the line on the diode is aligned towards its row.

MMJoy supports matrix of different sizes up to 8 by 8 buttons (e.g. 1 by 8 will work). Matrix size is chosen in Configurator.


##Connecting switches

##Buttons and switches variations
Some buttons may have more than two pins. Three pin buttons one central pin and two position indicators (one for on, one for off). 4-pin buttons have their pins connected in pairs.