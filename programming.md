# Programming the UPCB

Depending on how you obtained your UPCB, you may need to program the chip.

##Bootloader

If the main 18LF4550 chip has not been programmed for use with the UPCB at all, then first the bootloader must be programmed onto it.

###What you will need:

* PIC programmer capable of ICSP programming. I use a PICKIT2.
* The UPCB board must be assembled with the optional ICSP header.
* PIC programming suite (MPLAB IDE is recommended).

##Firmware

Installing or updating the firmware on the UPCB. 

### What you will need:

* Button Select USB cable for the UPCB, or PS3 USB cable and programming button option installed on UPCB.
* PDFSUSB program - available in the Microchip Libraries for Applications software package (as MCHPFSUSB). I had to download the Legacy version 2013-06-15, confirmed working under Windows 7 64-bit and Windows 10 64-bit. Get it from http://www.microchip.com/pagehandler/en-us/devtools/mla/legacy-mla.html . Make sure the 'USB Demo Projects' installation option is selected - nothing else is required. The program is added to the windows programs menu under the 'Microchip v2013-06-15' group.

### Procedure:

1. Plug the UPCB into a USB port on the computer, holding either the programming button, or if using the button select USB cable, both start and select buttons. It is recommended to unplug any piggybacked boards (xbox, dreamcast), although may work with them plugged in.
+ If the device doesn't find drivers (shows up as 'Unknown device' in windows device manager), update the driver software and point it at the installation location of the microchip applications package, it should find the correct drivers automatically.
+ Run the PDFSUSB program
+ Select the device from the 'Select PICDEM FS USB Board' dropdown menu - should show up as 'PICDEM FS USB 0 (Boot)'
+ Click 'Load HEX File' and select the appropriate .hex file from your UPCB release download.
+ If a dialog complaining about configuration data being different pops up, just click 'Yes'
+ Click 'Program Device'
+ A warning 'Failed to program Config Data' in the output display is normal, don't worry about it.
+ Your device is now programmed - unplug the UPCB and reconnect normally with a USB cable
