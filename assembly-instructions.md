# Assembly Instructions

## Outline

![UPCB diagram](https://raw.githubusercontent.com/wiki/fluxcorenz/UPCB/images/upcb-outline.jpeg)

[Bill of materials](bom)

## Guides

[How to Assemble a UPCB (v1.0)](http://www.instructables.com/id/ETNJA2CF23Z33K8/)

[Wolfsoft's UPCB v2.1 Assembly](http://wolfsoft.de/wordpress/?p=63)

[How to Create a Console Cable](http://www.instructables.com/id/E9SM77YF1Y7H1KH/)

[How to Create a USB Button Select Cable](http://www.instructables.com/id/EO5ISEYF2FRV8XH/)

[How to Upgrade the UPCB Firmware](http://www.instructables.com/id/E9A4ERZF2FRV8RG/)

[How to Install a UPCB in a HRAP2](http://www.instructables.com/id/EDZKJN6F2NOBR7S/)

[How to Piggyback a Dreamcast Controller](http://www.instructables.com/id/ELYFIVKF54HJ3K4/)

[How to Piggyback an Xbox360 controller](http://www.instructables.com/id/How-to-Piggyback-an-Xbox360-controller-on-a-Univer/)

[Amiga cable](http://wolfsoft.de/wordpress/?p=227)

## Other

### Schematics

You can download the [UPCB v2.1 schematics](https://mega.co.nz/#!vJsXxaZC!rbGeWPlXdt_uZ18HBXfW_QK9UUfnloDksZMk0fgaeW0) to get your own UPCBs fabricated.

### Version 1.0 PCB

The core is the 18LF4550 I/P 'PIC' microcontroller. The crystal is 20 MHz, and the unmarked resistors are just pull-ups, so any high resistance resistor will work (go with 4.7k ohms). C1 and C2 are just small ceramic caps; I've been using 0.1uf. Put them as close as possible to the two pairs of power pins on the PIC. The location and value of the C3 electrolytic cap is not too important; I've been using 33uF caps.

![UPCB version 1.0 PCB](https://raw.githubusercontent.com/wiki/fluxcorenz/UPCB/images/upcb-pcb-v1.png)

### Version 2.1 PCB

Changes:
- 20 pin IDC header used for button connector - support buttons 7 & 8
- 20 pin IDC header used for Xbox360 piggyback connector - support buttons 7 & 8, and add RB4 select line for Guide button
- 20 pin IDC header used for Dreamcast piggyback connector
- Fix output header wiring
- Remove power LED/availability of other LEDs
- Added 6-pin OPT_CON connector, earmarked for additional hardware for native Dreamcast support
- Added test pads for programming button

For those who need help assembling the rev 2 board, here is the board with the resistors and capacitors labelled, and the pinout for each direction/button. Buttons are labeled in their usual Street Fighter name: JAB, STRong, FIErce, SHOrt, FORward, ROUndhouse, SELect, STArt. EX0 is the optional fourth punch button, EX1 is the optional fourth kick button.

![UPCB version 2.1 PCB](https://raw.githubusercontent.com/wiki/fluxcorenz/UPCB/images/upcb-pcb-v2_1.jpeg)

### Dreamcast piggybacking 

Yes, just wire it up. Since Dreamcast pads use a common ground, you'll want to wire it up directly. Short to A, Forward to B, Up to Dpad Up, etc. The line marked RB0 should go to start. You don't have to wire Select up to anything if you dont want, but I would wire it up with a pair of diodes like this:

```
UPCB side              DC Side
Select------+---|<|-----A
            +---|<|-----Start

-|<|- is a diode
```

So it would act as a Taunt button for the Capcom games.
Remove the normal cable from the PCB. There are 4 wires (the fifth green one can be ignored for now) in that cable. Where the red wire went into the DC PCB, connect the VCC line from the UPCB. Black wire - GND from UPCB. White and blue are the real data lines. Connect them to DC_1 and DC_2.

### Xbox360 piggybacking 

Many Xbox360 pads don't use common grounds, so you have to make them use common grounds first. This requires the use of the analog switch IC's. The ones I am planning to use for mine are the MAX4611. Each chip has four lines going to it, and eight going out. If the line going in is low, it connects the two matching lines. High and it disconnects. So 3 of those chips will turn an xbox360 controller into a common ground setup.

```
UPCB side                                      Xbox360 side
Short----------MAX4611-------------- First point for 'A' button
                     +---------------Second point for 'A' button
```

And repeat for all 4 directions and 8 buttons.
Again cut the cable, wire the black to GND, red to VCC, and the two data lines to X360_1 and X360_2.