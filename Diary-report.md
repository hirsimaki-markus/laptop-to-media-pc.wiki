**Diary report**

**26.02.2019**

Decided on project idea. Formed group. Started disassembly of the latop (Markus, Atte)
**01.03.2019**

Created first sketches of the project, decided how to actually fullfil the course requirements (Markus, Niko)\
The initial design idea is to make a small and compact case with a motherboard in it. The motherboard will be controlled with the arduino and a sound sensor. We will add a board the make the controlling possible. Next step is to design that.\
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/scetch.png)

**11.03.2019**

Finished disassembly (Markus)
We also tested that the motherboard still works, nothing is broken as of yet at least.

**12.03.2019**

Polished scetches of the case design (Markus, Niko, Veli-matti). Created 3D model for case (Veli-matti)\
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/case/case-2.png)

**13.3.19**\
Polished 3D-model (Veli-matti). Designed additional board to control powerbutton with relay/transistor (Markus). 
Next step is to acquire relay/transistor and build test board. This is the first version of the board, and everything may change depending on what we need for the control system.

![](https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/pictures/board-milling.png)\

**15.3.19**\
Decided on using relay instead of transistor to control the power button due to transistor not being galvanically isolated (Markus)\
**17.3.19**\
Pushed updates into GitHub for this readme. Added pictures. (Markus, Veli-matti)
**20.3.19**\
![](https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/pictures/control_simulation.png)
Made the simulation for the voice control. (Niko) Started working on Arduino code, first version created (Atte, Niko). Polished 3D-model, designed (inkscape) and created first laser cut parts for the case. Created new version of the additional board and started drawing it in inkscape. New additions were transistor to control the relay and diode to limit power-off current from the relay coil. These were due to the 5v power from adrduino vcc being always on so the relay would not power off.
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/board1.jpg)\
Next step on the additional board is to design better system to connect spring powered testing pins to motherboard. Current approach of soldering them on to the additional board won't work since they will be too close to each other for soldering. We are considering on using some kind of holster to hold the pins on place and add wrapped wires instead of soldering. (Markus)
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/board2.jpg)
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/board3.jpg)\
We didn't have any major issues, our only problems were with the simulation (added a breakpoint without realising) and where to find the measurements for the components. Some of the documentation for those components wasn't nearly accurate enough for the project. We decided to measure the components ourselves and managed to continue with that.
**21.3.19**\
Created files for laser cutter and cut holster for spring spikes so that they can be easily held onto the extra board.(Markus)
**27.3.19**\
Simulated and created the first version of the voice control system. (Niko and Atte). We had a lot of problems with the sound sensor. The sensor or Arduino worked too slow for the system to be able to print the analog values. Without the printing, we couldn't figure out the optimal value for the analog signal, so that we could make it accurate enough without simply trying randomly as we had to randomly turn the screw as well to change the value of the potentiometer to tune the sensor. So instead of analog port, we decided to use the digital port. With the digital port we had to manually finetune the component to be accurate enough. Eventually we managed to get the tuning right and the system worked. Created first physical prototype for case. (Veli-Matti) Made the files for milling the board. (Markus)
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/sound_sensor.jpg)


**28.3.19**\
Milled two first versions of board. Both failed (Markus)
The boards had the holes in wrong places and the other one just broke.
Next step is to make figure out why they failed and make new ones.\
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/board_making.jpg)

**3.4.19**\
Worked on the actual voice system. (Niko, Atte and Markus) Markus did the board, Niko and Atte worked on the Arduino.
Worked on the first version of the lasercutting files for the case (Veli-Matti)
The first board worked with the sound system, but it was mirrored from actual one we need. The second board didn't work, we assume that either the diode or the transistor was broken, as the relay worked when tested.
Started working on the switch. (Markus)
We tested the second board with the multimeter, no power went through.
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/board_ready.jpg)
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/transistor.jpg)


**9.4.19**\
Created the lasercutting files (Veli-Matti) and started lasercutting the stand.

**10.4.19**\
Created the first version of piezo control files. (Niko)
Finished and checked the lasercutting files (Veli-Matti)
There wasn't any 3mm plywood to use, so we had to change the files to make it work with the 4mm plywood we could actually use in this project. This is because we had a lot of parts that have to fit together, and with the extra 1mm, the case wouldn't work as it was.
Finally figured out why the new board wasn't working, no components were burned, just that the transistor was the wrong way around. Fixed that and now we have a working board. We also tested the board with the sound system, and everything was working.

**15.4.19**\
Created the prototypes for both stand and the case. 
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/stand_prototype.jpg)
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/case_prototype.jpg)

**17.4.19**\
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/stand.jpg)\
Created the stand. Some minor problems with the stand as some of the parts didn't quite fit. We had to sandpaper the parts quite a bit to make them fit smoothly. 
Made and tested the control system. 
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/control_system.jpg)
**23.4.19**\
Worked on the final product. Had some big problems as the lasercutter wasn't working. Couple of the parts for the case weren't good enough and we needed to remake them. Markus and Veli-Matti decided to make the pieces supporting the motherboard with the tools from architecural department. Cleaned up the wiki and added some more pictures. (Niko)
Later we lasercut the last parts again and fitted the parts.
![](https://github.com/hirsimaki-markus/laptop-to-media-pc/blob/master/pictures/final_product.jpg)
When we were testing the voice control system to turn the computer on, it worked once, and then nothing worked at all for a while. We took all of the extra parts connected to the motherboard and tried it without them. Luckily the motherboard wasn't broken and we could continue with the project. Next step was to test with all of the components individually. As the computer worked with all of them later, we came to two possible conclusions, first, one or some of the components were poorly connected, or the computer overheated (unlikely).\
**24.4.19**\
Everything is now working and we have all of the parts ready. Now we started the final assembly. First of all, we glued legs for the motherboard. Some of them went to a bit wrong place and we had to take them out and place them back again.
Next step was to figure out the way everything fits inside the case.
While doing that, we tested everything. We thought that a short pulse would only put the motherboard to sleep, not completely shut it down. Thus we couldn't use the Arduino with the power from the motherboard. We got some batteries and started working with those. The first batteries were used, and didn't help much. For some reason, with less than 5V voltage, the system would just give the pulse over and over again without even checking the sound sensor. This obviously isn't optimal, so we tested what was wrong. Everything worked when we took power from another laptop or a power supply. Thus we figured out the reason was the lack of power.

**25.4.19**\
Finished the assembly. Put everything in place and figured out places for the components.\
**26.4.19**\
Remembered that we took the wifi-card away during the dismantling. Soldered that to its place (Markus) and glued the bottom to the sides. (Markus and Niko) Made final tests and installed the OS. (Markus)
![](https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/actual_final_product.jpg)