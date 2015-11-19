The supported chips are made by ATMEL:
at90usb646
at90usb1286
atmega32u4 (at 5 volt power supply and 16 MHz quartz).

These chips have hardware USB support for the updating their firmware. All you need is to flash the board and connect it to your PC.
Althoug you can solder the board for the chips yourself, it is more cost-effective to use existing boards based on these chips:

![Sparkfun "ProMicro"](http://i.imgur.com/Qz479fI.png)
Sparkfun "ProMicro" (atmega32u4, 18 pins available, 9 of them are available for the axes of the internal ADC directly)

![Arduino "Leonardo"](https://github.com/MMjoy/mmjoy_en/blob/master/img/Board%20pinouts/Pins_Arduino%5Bleonardo%5D.png?raw=true)
Arduino "Leonardo" (atmega32u4, 20 pins total, 12 of them are available for the axes of the internal ADC directly)

![Arduino "Micro"](http://i.imgur.com/OYFd0zD.png)
Arduino "Micro" (atmega32u4, 24 pin total, 12 of them are available for the axes of the internal ADC directly)

![PJRC "Teensy 2.0"](http://i.imgur.com/Pq3GYEi.png)
PJRC "Teensy 2.0" (atmega32u4, 25 pin total, 12 of them are available for the axes of the internal ADC directly)

![PJRC "Teensy ++ 2.0"](http://i.imgur.com/aAc3gCu.png)
PJRC "Teensy ++ 2.0" (at90usb1286, 46 pin total, 8 of them are available for the axes of the internal ADC directly)

What is the difference between the controllers?
All the functions of the joystick work the same on all boards and chips. The only difference is in quantity of abailable pins on a particular circuit board, the greater it is, the more legs can be connected directly to the buttons and axes.