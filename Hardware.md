## Operating and safety information:
* The SID chip produces heat, leave the flap of the TicTac candy box open when using it
* Only connect the SIDBlaster with the USB cable if you really need it, unplug it if you don't need it. 

## Connection and initial operation 
* connect your SIDBlaster to a free port of your Windows computer, USB hubs cause problems
* Connect the Audio-Out (at the front of the box) an amplifier or mixer console using an unsymmetrical (mono) cable. The second audio jack (at the back of the box) is an Audio-In.
* The SIDBlaster is recognized as an “USB Serial Converter” with the USB controller. It may be recognized as a COMx: device with ports  (device manager). In this case, you can deactivate VCP in “Expanded”. With older versions of Windows, installation of a driver by FTDI may be necessary, available at  http://www.ftdichip.com/Drivers/D2XX.htm

## Change of SID-Chip:
### Voltage jumper 
Plug the jumpers as indicated on the circuit board: for the old SID chip (6581) J1 must be open (12 V), for the new one (8580) it must be closed (9V). If you have the possibility, check the voltage at the SID chip socket with a multimeter.
### Other jumpers
JP2 & JP3 (blue) are for switching the filter capacitors.
JP4 & JP5 (green) for the paddle capacitors
For the 6581, place all jumpers on the left side (1-2)
For the 8580, place all jumpers on the right side (2-3) 
JP6 (white) (from Rev. 1.2 on) experimental, connects USB shield with mass; you may try it to counteract interfering noise.
