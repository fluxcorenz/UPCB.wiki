# Frequently Asked Questions

### So how does the UPCB know which system it's connected to?
Pins on the 15 pin connector that aren't used are tied either high or low. Based on which pins are tied where, the UPCB detects which system it is and acts accordingly. The pinouts must match what the UPCB expects exactly. The see the currently assigned values, check the [system select list](system-select-list)

### How would I make one of these?
Any way you like. You can make one one a breadboard, on some type of prototyping board like the one I've been testing with, etch your own PCB, have a PCB fab house make a PCB for you, whatever. Fabbed PCB's are available for sell: http://forums.shoryuken.com/showthread.php?p=3991373#post3991373 The files required to have your own manufactured are available here: [UPCB 2.1 Gerber files](https://mega.co.nz/#!vJsXxaZC!rbGeWPlXdt_uZ18HBXfW_QK9UUfnloDksZMk0fgaeW0)
I highly recommend having a professional fab house make them; doing that many vias by hand etching your own from those files would suck.

###How do I program the PIC in it?
Once the bootloader has been programmed on it, you use the USB cable to update the PIC.
In order to get the bootloader on it, that would require a PIC programmer of some sorts. Since it's only needed once, you just have to find someone to program it that first time. I'll happily program a PIC for anyone who sends them to me, as long as they send me postage for mailing it back.
Or you can get a PIC programmers and start learning microcontrollers. They're kinda fun.

###What's the deal with PS2 support?
The UPCB currently works marvelously for every Playstation 2 game I test it with. Previous problems have been eliminated. As of yet, I have not found any converters it works with, and since I've tested something like 4 different converters (old PSX->USB Radio Shack model, Pelican PS2->PS3, Innovation PS2->DC, and Magic Box PS2->Xbox) and none of them worked, I do not have high hopes for any other converters to work. [Side note: Magic Box and Innocation converters work just peachy with the UPCB's Saturn support.] This will be addressed in the future.

###You have USB. What about PS3 support?
PS3 support is in and working, including PSX button support. Tested successfully on 20GB, 40GB, and 60GB models, including backwards compatibility and PSX button.

###How is this different from a project box setup?
Good question. First of all, you can use project boxes with the UPCB. Just ground pin 9 so the UPCB thinks its connected to a Neo-Geo, and make sure the project box pinout matches. So, all of the advantage of a project box setup are there. Here's a short list of what makes the UPCB better.

1. If you do use project boxes, then any project box interface you make will have the benefit of programabilty (once I code programming into it)
2. Project box setups require a sacrifice controller, a project box, and a jack. For systems supported by the UPCB, you only require a cable (third party extension cables are tons cheaper than new controllers), a jack, and a hood (which are tons cheaper than project boxes).
3. Most project boxes can't really be securely attached. (GoPodular's IDC cable and velcro method is one exception) Using a D-Sub hood with thumbscrews means you can attach the cable very securely. If you tripped over an attached serial cable, you're PC would go flying. Project boxes have pressure and weight that can cause them to loosen.
4. Soldering wires into the D-Sub jacks is much cleaner and easier that some pad hacking.
5. If you do use project boxes and are using the optional Programming button, then any project box interface you make will also have the benefit of on-the-fly button remapping. These mappings can be permanently saved like every other system.
6. Tournament Mode is still usable with project box interfaces.

###What would this cost for me to make?
The most expensive item is easily the PIC. However, you can sample 3 of them for free from Microchip.com. The rest of the parts are pretty cheap. A Digikey shopping list is already in this thread; also kits with everything but the PIC are available to purchase: http://forums.shoryuken.com/showthread.php?p=3991373#post3991373

###What about Xbox360 support?
Unless someone cracks the protection Microsoft uses to make sure you use their controllers, it ain't gonna happen. You can still use a Xbox360 project box, or piggyback a Xbox360 PCB. More on the piggybacking in a bit.

###What about Dreamcast support?
Dreamcast is gonna be hard, but I havent given up hope on it. For a good while, Dreamcast won't be supported, but I hope to figure out how to do it eventually. You can still use a Dreamcast project box, piggyback a Dreamcast PCB, or use the working Saturn support with a Saturn->Dreamcast converter like the Innovation.

###So what's this about piggybacking?
Both of the main problem systems (DC and X360) use two wires for communication. So, it is possible to use an analog switch IC to ignore the wires from those controllers until we want them. What this means is that you can install the UPCB along side a DC or X360 PCB, connect them together all clean inside your stick, and have a Dreamcast or Xbox360 cable connecting to the jack on the back like normal. Unless they open the stick, it'll look just like the DC or Xbox360 was naturally supported.
**Piggybacked systems can NOT take advantage of button remapping, however they CAN take advantage of Tournament Mode.**

###What about the Xbox?
Xbox is now tested and working. There is not, nor will there likely ever be, support for Xbox memory cards or headsets.

###Gamecube? N64?
Gamecube support is in and works awesome. N64 should be dead easy to implement, but I don't have one to test with. As soon as I do, it'll be in.

###What's this about Smash Brothers working with a stick?
There are two Gamecube modes specifically for Smash Brothers: one simple mode that tries to capture the ease of the Wiimote-Only control scheme from Brawl, and another advanced mode that tries to make everything possible. Please read for more information, and feel free to suggest improvements. http://forums.shoryuken.com/showpost.php?p=5171213&postcount=477

###How big is the PCB itself?
82.2mm x 67.3mm. Assembled, its about 14mm tall depending on the components. One of the connectors hangs over the edge a little, making the assembled length about 85mm.

###What is the option Programming button do?
Support for recording and playback is expected, but is not implemented yet. The current features of having a programming button are:

1. Using a USB Button Select cable, you can press this instead of Start & Select to go into bootloader mode for reprogramming the PIC.
2. On-the-fly button remapping. Press the button you want to remap, hold down the programming button, hold down the buttons you want the original buttons to press, or none at all if that's your taste, and release the programming button. You can make your mappings permanent for that system by holding the programming button and pressing Start 3 times.
3. Turbo mode. Press and hold Program, then press and hold the button you want to adjust the rapid fire speed of, and move the stick up or down to adjust the speed. 'Fastest' is the same as no turbo at all.

###I hear about this 'button select' stuff, like the 'button select USB cable'. What other options are there when plugging the UPCB in?

- All Cables:
  - LK+MK+HK: Resets all button mappings to default. Works with ALL cables, not just PC/USB. Added in version 2.3
- Button Select USB cable:
  - Start+Select: Bootloader mode
  - Program: Bootloader mode
  - Start: Stick directions are reported to XY axis (PS3 left analog) instead of both XY axis and POV simultaneously
  - Select: Stick directions are report to POV hat (PS3 D-pad) instead of both XY axis and POV simultaneously (I may have these backwards)
  - Jab+Short: Xbox1 mode (added in 2.5)
  - Fierce+Roundhouse: Use Xbox360 piggyback
- Gamecube cable:
  - Start: Stick is reported to D-pad only instead of both D-pad and left analog
  - Select: Stick is reported to left analog only instead of both D-pad and left analog
  - Strong+Forward: Smash Brother Basic mode - Short is shield, Jab is A, Strong is B. Double tap a direction to dash. A+B+Direction does a smash attack using the C stick. Select is a dpad up taunt. A+Shield presses Z button instead of the two separate buttons.
  - Fierce+Roundhouse: Smash Brothers Advance mode -  Buttons same as Smash Bros. Basic, but include forward as 'jump' (just the Y button), fierce as 'run', and roundhouse as 'lock'. Shield button will do a half-pull on the trigger with no click unless the 'run' button is pressed as well; then it will do a full pull with click so you can choose which type of shield you need for hit recovery, L-cancelling, whatever. 'run' button also makes the analog stick report as all of the way in the direction you want, instead of just a little bit, so you can choose to walk or run, tilt or smash.'lock' button is for complex C-stick maneuvers. It locks the analog stick where its at, and your stick will control the C-stick until you release the lock button. So, to do Peach's floating b-air, jump and hold up on your stick, hold the lock button, and move the stick to the left or right.
- Genesis cable:
  - Select: Three button mode instead of default six button mode (just like the 'Mode' button on the original controller)

###What is the technical implementation of the turbo function?
The fastest speed is one frame on, one frame off. Next is two frames on, two frames off; three on, three off, and so on up to 255 (a little over four seconds on, four seconds off). Frame speed is determined by an internal time where needed (USB, Neogeo) or by when the console checks the controller (NES, SNES, PSX, etc)

###I'm having a problem updating the firmware with Vista. I'm receiving an 'error 997'
As seen at http://forum.microchip.com/tm.aspx?m=241830 - right click pdfsusb, properties, compatibility, set to XP or 2000 or so. Also check 'run as administrator' if you haven't disabled UAC.
In device manager, select the PIC18F4550 Family Device, right click properties, power management, uncheck 'allow the computer to turn off this device'
Run the program as admin (right click, run as admin [if this is available]). Should solve the problem.

###My buttons don't seem to be working properly, help!
Try plugging the stick in while holding down all three kick buttons. This resets the button mappings, and could well fix problems with buttons.