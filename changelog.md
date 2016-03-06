# Changelog

## v2.7 2015-05-24

- Re-wrote NES code - now works much better on PAL hardware. However you will need to either modify the PAL console (shorting the diodes in the controller port PCBs) or add resistors to the NES UPCB cable. I recommend the former - it works better with piggybacked 360 controllers.
- Added a new Saturn controller variant which mimics the Saturn 3D controller in digital mode. This seems much more stable, however requires a different cable, and also doesn't currently work with Action Replay menus. I hope to fix the latter.

## v2.6 - 2015-04-27

- N64 support. Default mode is to report stick as both d-pad and analog stick. Plug in while holding Start to report as d-pad only, or while holding Select to report analog only.

## v2.5 - 2008-12-29

- Tournament mode commands are the same as before (up+start+select to turn on tournament mode, down+start+select to turn off tournament mode) but tournament mode will not turn off until the start button is released (so there will not be any accidental select+start command received by the console). If you need to turn on tournament mode without the system seeing a Start+Select command, hold Up before pressing them. As requested by DeepThoughts.
- Xbox (original) is a select-able option with a USB button select cable by holding Jab and Short when plugging in. If you have a USB->Xbox adapter, you can use that along with your button select USB cable instead of making a standalone Xbox cable if you like.
- Expanded Xbox commands. Thanks to kiimao and DeepThoughts.
    * Back+direction=right and left analog in that direction
    * Back+Jab:Left Stick click
    * Back+Short: Right Stick click
    * For Six button sticks only:
        * Back+Fierce=Left trigger
        * Back+Roundhouse=Right trigger
    
    If both Back and Start are pressed, then the commands sent will be both the Select commands above AND the original commands.

## v2.4 - 2008-07-23

- PS3 USB code tweaked a little to get PS2 backwards compatibility working on 20 and 60 gig models. 100% success rate so far, but that's only on two models tested.
- Tournament mode now also disables all program button functions like turbo or remapping. This is in case the program button is in potential mashing areas; an accidental turbo activation, button remapping or whatever could not only cost a match, but maybe even DQ someone.

## v2.3 - 2008-07-14

- Bugfix in PS3USB: Extra0 (Fourth punch) was checked for both R1 and R2, and Extra1 (Fourth kick) was not checked for anything; corrected so Fourth punch is R1 and Fourth kick is R2.
- Bugfix in button mapping for configurations with extra buttons.
- Added: Holding the three kicks (Short, Forward, and Roundhouse) during startup with any cable will reset all saved mappings to default.

## v2.2 - 2008-07-09

- PS3 support now includes the PSX/Home button (start+select pressed together). Controller reassignment, game exiting, all of that. PS2 backwards compatibility games untested.
- PC USB support has been removed, since the PS3 part works fine on PCs. The same stick options (default: stick is reported as both POV hat and X/Y (PS3 D-pad and Left analog respectively). Holding down Start when plugging in: POV hat/D-pad only. Holding Select when plugging in: X/Y Left analog only) remain.

## v2.1 - 2008-07-02

- Xbox support added. Button mapping has Fierce and Roundhouse as White and Black, and the extra buttons, if you have them, are the triggers. If any tweaks are suggested for other modes or mappings or analog/analog click support needed (maybe to work on freaky emulators or some such), feel free to request as that's easy to do.

## v2.0 - 2008-06-28

- All of the USB code has been moved away from the Microchip code I've been using until now. The new code, based on work by Brad Minch, is much easier to understand and use. With every trace of Microchip written code gone, all of the code is now be released under the GPL. All code that goes into the UPCB will remain open for everyone to use, whether added by me or someone else.
- USB code has been split up in a way to facilitate having multiple USB cores. I've added the basis for SIXAXIS and Xbox1 cores, but has of yet they do not work on real hardware. More investigation into the what all takes place on real hardware will be needed.
- PC USB updated so each firmware revision has a different ProductID. Now, the firmware revision and version will be displayed in the Control Panel applet.
- Turbo support is now in. Relax, I know not everyone wants it, but it's the stepping stone I needed to tackle before record and playback gets implemented. Available for most consoles but not all (yet).
- Fixed bug with Extra0 and Extra1 buttons in BP revision not being reported.
- The .hex files no longer have the bootloader in them. If you're programming a PIC for the first time using a PIC programmer, burn the BOOTLOADER.HEX. If you're using the bootloader program and USB cable, you don't care about any of this, just pick the one you want an go.
- UPCB.hex files do not include EEPROM or config settings anymore. The good part of this is that updating won't erase your button mappings. Down part is that the bootloader program will give you a scary "WARNING - Failed to program CONFIG DATA" message. You can ignore that warning, and everything will be fine.

## v1.B - 2008-06-18

- USB code tweaked to support PS3 properly. Currently no Home button support, but Im working on that, and if appears that if you have an up to date firmware, Home button is not required for BC games. I played some Tekken 3 and SFA:3 just peachy with it.
- USB buttons tweaked around to match what the PS3 expects, so Short is [], Strong is triangle, etc.
- Added stick mode to the USB support in case any PS3 or PC games get conflicts between the XY stick and the POV hat. Holding Start when plugging in will make the POV hat (PS3 d-pad) the only one reported, and holding select when plugging in will make the XY stick (PS3 left analog stick) the only one reported. By default, both are reported.

## v1.A - 2008-06-05

- Gamecube Smash Brothers advanced and basic modes: Select button taunt changed to Up from down to match the SSB Melee taunt.
- Gamecube Smash Brothers Basic mode: A+Shield presses Z button instead of the two separate buttons.
- Gamecube normal mode: When Select is held, arcade stick controls the C-stick.
- Full tested Saturn support. Works on real hardware and all tested converters.
- Sega Genesis support. Works as a six button Genesis controller by default, tested in Streets of Rage 2 and SF:NC. In case any games freak out, holding Select when plugging in will force three button mode, just like the original controllers did. Note: Because of the difficulty in responding fast enough, Genesis support does not include button remapping. This will likely be added later, but its a very low priority.

## v1.9 - 2008-05-24

- EEPROM Defaults. The EEPROM where the button mappings are saved are checked on boot; if they've been wiped (from installing a new UPCB .hex firmware), it auto sets up default mappings for everything.
- Button select USB cable can be used for xbox360 piggybacking by holding Fierce and Roundhouse when plugging in.
- Extra 'RB4' line on the piggyback connector will go low if both start and select are pressed, so that line can go to the guide button on the 360 pad or whatever other devious stuff you want.
- GAMECUBE! Tested and working on both original Gamecube and on Wii.

## v1.8 - 2008-03-12

- NES support corrected. Pinout for a NES UPCB cable is different from what was in the previous versions. Please make sure to check the current nes.h file for the right pinout. Sorry Chaosdragon13, but it would refuse to work the way it was originally written. Flip the two pins (D-sub pins 12 and 13) and it would work just peachy.

- SNES code updated to match the newer, better NES code. Tested and works awesome, so the NES and SNES have been moved to the tested and supported list on the first post.

- Sega Saturn support still doesn't work on real hardware yet, but in attempting to get it there, the code was streamlined a bunch. Previously, the Magic Box adapter would lag a bit, but with the streamlined code, it works very very well. So, the Saturn code is improved, and getting it working on real hardware is next.

- PC/PS3 USB code now reports the stick to BOTH the d-pad (POV hat) and left analog stick (XY-axis). Hopefully this will help with some PS3 games, and also make it easier to use PC games, like doujin fighters/shmups, that will only use the XY axis for movement.


## v1.6 - 2007-07-20

- Button mappings can now be made permanent by holding the programming button down and pressing Start three times. There is a different storage area for each system, so your Neogeo layout can be completely different from your PSX layout which is different from your Saturn layout, etc.

- Amiga CD32 support. Big thanks to StreetSkiver for pointing me in the right direction for learning how that pad works. Untested, because I don't have a clue who actually owns a CD32.

## v1.5 - 2007-06-29

- PiggyBack mode is fully implemented and tested. While using a Piggyback controller, button remapping via the Programming button is NOT available, but Tournament Mode *IS* available.

- Tournament Mode is in. You can disable the Start button by pressing Select+Start+Up at any time, and re-enable the Start button by pressing Select+Start+Down. This does NOT require any special setup, it works in all configurations and systems.

## v1.4 - 2007-06-15

- On-the-fly button remapping. Hopefully I can explain this in English decently; I know I can be hard to read sometimes. If you are using the optional programming button, you can use it to remap the buttons on your stick. It works like this: Hold down the button you want to remap, hold down the programming button, hold down the buttons you want the original button to activate, and release the programming button. If there are no buttons pressed when you release the programming button, then the first button will be disabled. You can change the button mapping around, disable buttons, and make a single button press multiple console buttons. There is support for only 8 buttons to remap, so if you're using the two additional button option, then start and select can't be remapped; otherwise, they can. You CAN use this as a way to disable the start button for tournament mode; just press start, press program, release start, release program. To reset a button to original, hold down the button, press and release program. All mappings are reset when unplugged. A true tournament mode not requiring a program button is planned in the future.

- Initial code for GameCube support, but doesn't work yet. I may have to write it all in Assembly to make sure the timing is right.

- USB device identifier is updated based on the revision (e.g. 1.4) number and the option mode (L for LEDs, B for Buttons, X for no option 'Base', 'P' for programming) If you go into Device Manager, Human Interface Devices ->USB Human Interface Device, right click Properties, you'll see it listed under Location.

- Please only select the HEX version that matches your stick. If you are not using a programming button, don't use a version ending in P. If you're not using LEDs or the extra buttons, choose the 'X' base version. You'll have better performance by matching it up as best you can.


## v1.3 2007-06-05

- PSX and PS2 are FULLY working! Testing in both player ports in CvS2, MvC2, Tekken Tag, and VF4:Evo, works beautifully. I changed the code to keep a closer eye on the ATT line, and it seems to have done the trick.
- Extra button option is used in the USB (PC and PS3) code as the L1 and L2 equivalents, Saturn code as L and R, PSX code as L1 and L2.

## v1.2 - 2007-05-31

- All USB code consolidated into usbtemplate.c and usbtemplate.h. This should make adding other USB devices side by side a bit easier than fishing through too many files that go 4 subdirectories deep.
- usbtemplate.h includes the needed pin-out information for making the different USB cables.
- Added support for EJP/Jaguar and 3DO. Both are untested.
- Added a config.h to hold the different selectible configuration options, like LEDs and buttons on the unused lines.
- Changed the HID descriptor back to the Radio Shack converter. Now works on PS3.

## v1.1 - 2007-05-17

- Hardware change: pullup resistor to RB4/D-Sub pin 9. Will now only need to solder to pin 9 on controller cables for Neo-Geo cables.
- Added support for additional consoles:
  - NES
  - SNES
  - Genesis (3-button)
  - TurboGrafx-16 (togglable between 2 and 6 button operation, including autofire for the two button mode)
  - Saturn (including Innovation converter)
- Documented source for cable creation instructions

## v1.0 - 2007-05-10?

- Neo-Geo support
- ???