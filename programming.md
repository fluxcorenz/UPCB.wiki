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

### What you will need;

* Button Select USB cable for the UPCB, or PS3 USB cable and programming button option installed on UPCB.
* PDFSUSB program - available in the Microchip Libraries for Applications software package (as MCHPFSUSB). I had to download the Legacy version 2013-06-15, confirmed working under Windows 7 64-bit and Windows 10 64-bit. Get it from http://www.microchip.com/pagehandler/en-us/devtools/mla/legacy-mla.html . Make sure the 'USB Demo Projects' installation option is selected - nothing else is required. The program is added to the windows programs menu.