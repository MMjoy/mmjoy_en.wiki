1) Download the firmware archive and unpack.
You may not use Russian characters in the path to the firmware file and configurator is not recommended to use folders and paths with spaces in the names.
ie definitely dead case is to lay down the project files to the "Desktop" or "My Documents" on the Russian version of Windows.
here in the example project files are unpacked to the root of the C: drive
2) Connect the shawl controller USB.
Windows will detect a new device and is likely to offer to install the driver. If there is no proposal to install drivers, this can be done manually.
Run the "Device Manager" (to far to walk run configurator "JoySetup.exe" go and hock "firmware" and click "Device Manager").
We find our new device, it will be under an exclamation point, and click the right mouse button, select "Update Driver".
The next step specify where to find the driver (this is the folder where the extracted project files). In my example, this is "C: \ MMjoy2".
During installation, it may happen that Windows will warn the publisher used the absence of a signature for the driver, select the item "I would like to install."
because drivers are updated periodically developers Arduino project of this message can not be.
Successful completion of the driver installation, Windows will detect the device as an "Arduino Leonardo".
In the "Device Manager" under "Ports (COM & LPT)" will be a new device "Arduino Leonardo (COMxx)".
I draw your attention that the "COMxx" number "XX" is casual, not necessarily because in my example.
Moves in bootloader mode on headscarf ProMicro need to briefly close and release the two neighboring contact GND and RST
(Leonardo on the boards, and Micro is a button). The device "Arduino Leonardo (COMxx)" will disappear, replaced by a new device and Windows will install new drivers.
If all goes well it will be a new device "Arduino Leonardo bootloader (COMyy)" carefully and pay attention to that "COMyy" another number.
If the device does not appear, but most likely it will be for the first time, you need to wait a moment and repeat the re-crossing point in the bootloader, and Windows will display a new device.
A little about the headscarf Arduino, these scarves operate in two modes:
the first is the actual "working" mode of execution of the main program of the sketch, in this mode the handkerchief in the OS is displayed as "Arduino Leonardo (COMxx)".
the second is the "service" mode firmware upgrade "Arduino Leonardo bootloader (COMyy)". This mode is active only 8 seconds on the card will automatically switch
the first "working" mode.
I highly recommend a few times to try to switch modes and visually verify this via the "Device Manager", then it will be clear to operate in the configurator.
3) Firmware
Open the program configurator, go to the tab "Firmware"
select the firmware file "Firmware_lufa_ [MMJOY2.ATMEGA32U4] .hex" (it will be in the folder where to unzip the file).
chip select "atmega32u4"
Loader Type "Arduino"
and port is entered in the port number that appears in bootloader mode "Arduino Leonardo bootloader (COMyy)". the prefix "COM" is obligatory, in Latin !!!
When all fields are filled in, goes to the bootloader (remember RST + GND, or the button where it is).
The device "Arduino Leonardo" disappears from the list, if the COM port has been correctly specified field will be green, it's a sign that it is time to press the button "Upload firmware".
If everything was done correctly and on time, a new "black" window will be displayed where the process of performing the firmware.
Successful completion of the firmware. there is a new device "MMJOY2", Windows installs the driver again and can ask for a reboot.
Next you need to move on to the connection axes and buttons, and configuration.