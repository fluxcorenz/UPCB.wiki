# Assembly Instructions

## Outline

![UPCB diagram](http://i.imgur.com/5EqZFhz.jpg)

## Instructables guides

[How to Assemble a UPCB](http://www.instructables.com/id/ETNJA2CF23Z33K8/)

[How to Create a Console Cable](http://www.instructables.com/id/E9SM77YF1Y7H1KH/)

[How to Create a USB Button Select Cable](http://www.instructables.com/id/EO5ISEYF2FRV8XH/)

[How to Upgrade the UPCB Firmware](http://www.instructables.com/id/E9A4ERZF2FRV8RG/)

[How to Install a UPCB in a HRAP2](http://www.instructables.com/id/EDZKJN6F2NOBR7S/)

[How to Piggyback a Dreamcast Controller](http://www.instructables.com/id/ELYFIVKF54HJ3K4/)

[How to Piggyback an Xbox360 controller](http://www.instructables.com/id/How-to-Piggyback-an-Xbox360-controller-on-a-Univer/)

## Other

### Schematics

You can download the [UPCB v2.1 schematics](https://mega.co.nz/#!vJsXxaZC!rbGeWPlXdt_uZ18HBXfW_QK9UUfnloDksZMk0fgaeW0) to get your own UPCBs fabricated.

### Version 1.0 PCB

The core is the 18LF4550 I/P 'PIC' microcontroller. The crystal is 20 MHz, and the unmarked resistors are just pull-ups, so any high resistance resistor will work (go with 4.7k ohms). C1 and C2 are just small ceramic caps; I've been using 0.1uf. Put them as close as possible to the two pairs of power pins on the PIC. The location and value of the C3 electrolytic cap is not too important; I've been using 33uF caps.

![UPCB version 1.0 PCB](http://i.imgur.com/I004AJG.png)

### Version 2.1 PCB

Changes:
- 20 pin IDC header used for button connector - easier support for buttons 7 & 8.

For those who need help assembling the rev 2 board, here is the board with the resistors and capacitors labelled, and the pinout for each direction/button. Buttons are labeled in their usual Street Fighter name: JAB, STRong, FIErce, SHOrt, FORward, ROUndhouse, SELect, STArt. EX0 is the optional fourth punch button, EX1 is the optional fourth kick button.

![UPCB version 2.1 PCB](http://i.imgur.com/wf1rCTF.jpg)