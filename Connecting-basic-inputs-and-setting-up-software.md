#Connecting basic inputs
##Input types
[A button or a switch](https://en.wikipedia.org/wiki/Switch) sends the signal by creating a link between two pins, letting the force flow through it. (Some buttons may have more than two pins. Three pin buttons one central pin and two position indicators (one for on, one for off). 4-pin buttons have their pins connected in pairs (effectively, two buttons actuated by one press simultaneously).

An [encoder](https://en.wikipedia.org/wiki/Rotary_encoder) is a rotary switch that returns discrete values to the board.

An axis input  is a continuous signal that can be received from either an analogue [potentiometer](https://en.wikipedia.org/wiki/Potentiometer) or digital sensor (like [Hall sensor](https://en.wikipedia.org/wiki/Hall_effect_sensor)).

Here is the schematics of connection different inputs to arduino with MMjoy on board:
![Connection examples](https://github.com/MMjoy/mmjoy_en/blob/master/img/Hardware%20connection/common_hardware_connections.png)

##Connecting axis
Connection of axis is fairly straightforward: two pins of potentiometer/sensor are connected to power and ground, and center pin goes to Axis pin on the board (see [board pinouts](https://github.com/MMjoy/mmjoy_en/wiki/Controllers-(compatible-base-boards)))


##Connecting buttons
###Single button connection
Buttons and switches have at least 2 contacts and thus require 2 pins. They will send the signal by connecting them. Any board pin, except for the service ones (Reset/GND/VCC/AREF), can be used for a button

The connection of button to your board is fairly simple. To avoid ghost button presses you have to use diodes (e.g. 1N4148) after each button:
![One button connection](https://github.com/MMjoy/mmjoy_en/blob/master/img/Buttons%20and%20axis/Button_02.png?raw=true)

###Button matrix
To increase the number of buttons that can be connected to MMjoy, you can use a [button matrix](http://pcbheaven.com/wikipages/How_Key_Matrices_Works/), as in MMjoy predecessors MJoy8 and MJoy16:

![connection example](https://github.com/MMjoy/mmjoy_en/blob/master/img/Hardware%20connection/Button%20matrix%20fritzig.png)

Each button in matrix has its own ROW:COLUMN address. Again, to avoid ghost button presses you have to use diodes (e.g. 1N4148) after each button. You have to place it so that the line on the diode is aligned closer to buttons row wire.

MMJoy2 supports matrix of different sizes up to 10 by 10 buttons (e.g. 1 by 10 will work). Matrix size is chosen in JoySetup.exe configuration program.

Here is an example of button matrix on prototype board:
![button matrix photo](https://github.com/MMjoy/mmjoy_en/blob/master/img/Hardware%20connection/Button%20matrix%20photo.jpg)


###Shift registers
[A shift register](https://learn.sparkfun.com/tutorials/shift-registers) is another way to connect a huge amount of buttons to limited inputs. It reads the inputs of the buttons connected to it and feeds this information into the Arduino in form of a byte array. For example, one 74HC165 shift register supports up to 8 buttons connected to a single pin on your base board. What is even cooler, shift registers can form a chain.
![Shift register project](https://github.com/MMjoy/mmjoy_en/blob/master/img/Hardware%20connection/Shift%20register%20project.jpg)
You can find this and other designs in the MMjoy2/PCB folder in the archive or in the [repo](https://github.com/MMjoy/mmjoy_en/tree/master/PCB).
Connection of a shift register to the board depends on its type. MMjoy2 software supports 74HC165 and 4021 shift registers.

Here is an example of shift register 74HC165 soldered to the PCB:
![Shift register1](https://github.com/MMjoy/mmjoy_en/blob/master/img/Hardware%20connection/Shift%20register%20photo.jpg)
#MMjoy2 basic software setup
To let the board know what kind of input to expect, you will have to setup the software and write your config to the board. In the following section I will describe the possible configuration options.

## Define input pins
On the [compatible boards page](https://github.com/MMjoy/mmjoy_en/wiki/Controllers-(compatible-base-boards)) you can see that each pin has an address assigned to it in square brackets (D0, F0 etc). For each of you inputs that you have connected you will have to set the appropriate pin, so please memorize them.

##Axis options


##Button options
### Modes
For different type of inputs you can employ diffent modes: <br>
**Switch mode** means the virtual button will be pressed when 1) the button is pressed and 2) the button is released. <br>
**Switch on mode**  activates virtual button only when the real button is pressed<br>
**Switch off mode**, on the contrary, activates virtual button only when the real button is released<br>
**Soft tumbler mode** will act as software button fixation: when you pressed the button for the first time the virtual <br>button will be activated, when you press it the second time - virtual button is deactivated.<br>
**Encoder mode** is activated automatically for encoders set in the designated section. In this mode the activation of encoder positions is stored, and you can spin the encoder with a drill - and the board will store them and feed into the PC gradually, according to the timers set (see below)<br>

### Shifts
After defining shift registers in the designated section of the configurator, you can assign different virtual buttons to the same hardware button+shift combination

### Timers
You can set the duration of timers in the designated section of the configurator. **Timer on** sets the time for which your virtual button will be pressed. **Timer off** sets the time for the period when you will not be able to activate the virtual button again. 
Consider using an encoder for example. You can spin the handle really fast, and the PC will not be able to register the button presses properly. Setting the timers for encoder will let the PC receive stable length of virtual button presses.
The other case it may be useful for is a bad shimmering button - when holding it will give you multiple unwanted virtual button presses. This may be avoided by employing timers.