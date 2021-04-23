#### FTDI driver
The SIDBlaster is recognised by Windows as a “USB Serial Converter”.
It may be recognized as a COMx device with ports (in Device Manager). Edit: Your Sidblaster have to be flashed correctly with the ftdi prog tool and the template from the SIDBlaster project in this case. The actual hardsid.dll don't accept incorrect flashed SIDBlasters.
With older versions of Windows, installation of a driver by FTDI may be necessary, available at: [FTDI](http://www.ftdichip.com/Drivers/D2XX.htm)

#### hardsid.dll
Is the “driver” of the SIDBlaster, so to say. It comprises a reprogrammed DLL of the Hardsid, thus, software programmed for the Hardsid becomes compatible for the SIDBlaster. Originally created by Stein Pedersen, the library was ported for MACOS and Linux by Ken Handel in 2021.

Download the hardsid.dll from https://github.com/gh0stless/SIDBlaster-USB-Tic-Tac-Edition 
Copy the suitable DLL (32bit or 64bit) in the program folder of the program you want to use (64bit is only needed for the 64bit version of Vice)

#### Vice64
The famous C64 emulator supports up to 3 SIDBlasters. In the simplest case, you now have a C64 with original sound. But you can also use the SIDBlaster with Vice64 as a MIDI expander, by activating the MIDI emulation, and load a synthesizer program like Station64. Only Windows.

#### Acid64
Best SIDBlaster support, if you have several devices you can even play stereo and 3SID tunes. Only Windows. Version 4 no longer supports the Sidblaster.

#### SidPlay2
Good SID player; suitable as a jukebox because of playlists . Only Windows.

#### GoatTracker
Tracker. Only Windows. 

#### AIASS
A Max/MSP-extension to make a SID synthesizer available in Max/MSP or Max4Live. A VST is also available. Available for Windows, MACOS and Linux.

#### Cloando‘s C64 Forever
Also compatible. Just copy the hardsid.dll in the folder of Vice. Then, enter"-sidenginemodel hardsid" in the option „custom parameters“. C64 Forever is Windows Only. 

#### JSIDPlay2 4.0
JSIDPlay2 is a fantastic C64 content media player. In the current version it has the best SIDBlaster support. It may not be as handy as ACID64, but once you have familiarized yourself with it, it is a very powerful and comprehensive program. Available for Windows, MACOS and Linux.
