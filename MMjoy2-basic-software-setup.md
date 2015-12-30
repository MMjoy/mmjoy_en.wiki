Let the board know what kind of input to expect, you will have to setup the software and write your config to the board. In the following section I will describe the possible configuration options.

## Define input pins
On the [compatible boards page](https://github.com/MMjoy/mmjoy_en/wiki/Controllers-(compatible-base-boards)) you can see that each pin has an address assigned to it in square brackets (D0, F0 etc). For each of you inputs that you have connected you will have to set the appropriate pin, so please memorize them.

#Axis options
tbd

#Button options
## Modes
For different type of inputs you can employ diffent modes: <br>
**Switch mode** means the virtual button will be pressed when 1) the button is pressed and 2) the button is released. <br>
**Switch on mode**  activates virtual button only when the real button is pressed<br>
**Switch off mode**, on the contrary, activates virtual button only when the real button is released<br>
**Soft tumbler mode** will act as software button fixation: when you pressed the button for the first time the virtual <br>button will be activated, when you press it the second time - virtual button is deactivated.<br>
**Encoder mode** is activated automatically for encoders set in the designated section. In this mode the activation of encoder positions is stored, and you can spin the encoder with a drill - and the board will store them and feed into the PC gradually, according to the timers set (see below)<br>

## Shifts
After defining shift registers in the designated section of the configurator, you can assign different virtual buttons to the same hardware button+shift combination

## Timers
You can set the duration of timers in the designated section of the configurator. **Timer on** sets the time for which your virtual button will be pressed. **Timer off** sets the time for the period when you will not be able to activate the virtual button again. 
Consider using an encoder for example. You can spin the handle really fast, and the PC will not be able to register the button presses properly. Setting the timers for encoder will let the PC receive stable length of virtual button presses.
The other case it may be useful for is a bad shimmering button - when holding it will give you multiple unwanted virtual button presses. This may be avoided by employing timers.

