# Project about converting old laptop into media pc

### Introductory Report
**Short description of the concept**\
<img align="right" src="https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/pictures/original.png" width="230" height="170">
The basic concept is to convert an old laptop into compact media-PC that will fit nicely next to TV.
This will be done by removing all unnecessary parts that take up space. These removed parts include atleast the following: display, keyboard, battery, casing and disc drive. Sensor will also be added to detect some light or sound sequence to turn on the PC. The sensor will be connected to Arduino which will in turn drive relay to control the powerbutton embedded in the motherboard.
   
**Description of how you arrived at your design**\
<img align="right" src="https://raw.githubusercontent.com/hirsimaki-markus/laptop-to-media-pc/master/animations/spinning-pc.gif" width="230" height="170">
We arrived at the current design by trying to achieve the best performance and asesthetical feeling. The design will use laser cut wood for most parts of the case and move around some components like ports and speakers. Some details are still open such as the exact orientation of the motherboard and how it will be secured to the case. The most promising approach is to use simple extension nuts from hardware store with rubber o-rings to mount the motherboard in place onto the case and create removable panel to access it. Cooling will be done by using existing heat pipe in the laptop in addition to a new fan.
    
**Other options you considered while deciding on your design**\
Various other approaches were considered regarding the orientation of components and choice of materials. For controlling the power button we also considered using transistor instead of relay. Using transistor however is more problematic approach as it will require calculating voltages and finding out relative polarities of the connectors.

**Bill of Materials**
- [x] Plywood for case
- [x] Any Arduino, preferably Pro Micro
- [x] Low voltage relay that can be driven by Arduino
- [x] Additional board that connects to the motherboard, milled at fablab
- [x] Arduino combatible light and sound sensors
- [x] Testing pins to connect additional board to motherboard without soldering
- [x] power button to bypass relay logic manually when needed
