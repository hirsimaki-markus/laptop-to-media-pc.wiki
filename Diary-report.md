**Diary report**

**26.02.2019**

Decided on project idea. Formed group. Started disassembly of the latop (Markus, Atte)
**01.03.2019**

Created first sketches of the project, decided how to actually fullfil the course requirements (Markus, Niko)

**11.03.2019**

Finished disassembly (Markus)

**12.03.2019**

Polished scetches of the case design (Markus, Niko, Veli-matti). Created 3D model for case (Veli-matti)

**13.3.19**\
Polished 3D-model (Veli-matti). Designed additional board to control powerbutton with relay/transistor (Markus). Next step is to acquire relay/transistor and build test board.

![](https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/pictures/board-milling.png)\

**15.3.19**\
Decided on using relay instead of transistor to control the power button due to transistor not being galvanically isolated (Markus)\
**17.3.19**\
Pushed updates into GitHub for this readme. Added pictures. (Markus, Veli-matti)
**20.3.19**\
![](https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/pictures/control_simulation.png)
Made the simulation for the voice control. (Niko) Started working on Arduino code, first version created (Atte, Niko). Polished 3D-model, designed (inkscape) and created first laser cut parts for the case. Created new version of the additional board and started drawing it in inkscape. New additions were transistor to control the relay and diode to limit power-off current from the relay coil. These were due to the 5v power from adrduino vcc being always on so the relay would not power off. Next step on the additional board is to design better system to connect spring powered testing pins to motherboard. Current approach of soldering them on to the additional board won't work since they will be too close to each other for soldering. We are considering on using some kind of holster to hold the pins on place and add wrapped wires instead of soldering. (Markus)\
We didn't have any major issues, our only problems were with the simulation (added a breakpoint without realising) and where to find the measurements for the components. Some of the documentation for those components wasn't nearly accurate enough for the project.
**21.3.19**\
Created files for laser cutter and cut holster for spring spikes so that they can be easily held onto the extra board (Markus)
**27.3.19**\
Simulated and created the first version of the voice control system. (Niko and Atte). A lot of problems with the sound sensor. The sensor or arduino worked too slow for the system to be able to print the analog values. Instead of analog port, we decided to use the digital port. With the digital port we had to manually finetune the component to be accurate enough. Eventually we managed to get the tuning right and the system worked. Created first physical prototype for case. (Veli-Matti) Made the files for milling the board. (Markus)

**28.3.19**\
Milled two first versions of board. Both failed (Markus)

**3.4.19**\
Worked on the actual voice system. (Niko, Atte and Markus) Markus did the board, Niko and Atte worked on the arduino.
Worked on the first version of the lasercutting files for the case (Veli-Matti)
The first board worked with the sound system, but it was mirrored from actual one we need. The second board didn't work, we assume that either the diode or the transistor was broken, as the relay worked when tested.
Started working on the switch. (Markus)

**9.4.19**\
Created the lasercutting files (Veli-Matti)

**10.4.19**\
Created the first version of piezo control files. (Niko)
Finished and checked the lasercutting files (Veli-Matti)
There wasn't any 3mm plywood to use, so we had to change the files to make it work with the 4mm plywood we could actually use in this project. This is because we had a lot of parts that have to fit together, and with the extra 1mm, the case wouldn't work as it was.
