**3.1 Aim of the project**

In the summary report, reiterate the aim of the project (What was your final concept and how did you arrive at it, what design choices and fabrication decisions you made in the process).

**3.2 Your final product and its parts**

Describe the elements of your final artifact and how they were produced (who has done what, how has been produced: what software, hardware, equipment, processes, practices have been employed).

Illustrate the process, steps, intermediate and final results with pictures and videos.

Add links to the source files. All the source files should be stored in the repository.

Add links to binary files (if they are created) and store the binary file in the repository.

Add the presentation file (e.g., the power point file) and the link to it.

**3.3 Lessons learned**

The following reflections by indvidual members and/or as entire team:

What lessons (skills, knowledge, practices) have you learned?
What recommendations would you give to others doing a similar project?
What ideas you got for future work or study?

**3.4 Feedback to course responsibles**

 Any feedback you want to leave to course responsibles as individual members and/or as a team.\
**3.1 Aim of the product**\
Our aim of the project was to create a small, good-looking PC with a sound control system from an old laptop. Our final concept was a case with a separate stand for ease of movement.\
We wanted to make a volume control system with the same principle as what we had in the turning the computer on and off. We decided not to do that as we had a lot to do even without it. We had to make several attempts at making only one board to control the PC, doing to others later would have been easier with the extra experience, but still would have taken a lot of time we didn’t have.\
We decided to work to make the main system as good as possible, so to make a working system to control the PC turning on and off, and make a good looking case for the PC. Another important thing was to make the insides decently neat, to be able to possibly continue with this project later on and to add new things.\
**3.2 Final product**\
The final concept there was to have a system that counts sharp sounds (as long as there isn’t too long delay between them) and when the system has heard 3 sounds, in our case claps, it will give a pulse to the wires that will short-circuit the power button, turning the PC on. Obviously, the same will work to turn the PC off.
We also added a pushbutton for emergencies, so that the PC can be turned on even if the Arduino isn’t working or if the environment is too loud for the sound system to be effective.
We power the arduino using 4 2V batteries.\
So the arduino has:\
Power supply\
A sound sensor\
A piezo buzzer\
The board that turns on the PC\
The piezo will just give a simple sound to notify the user that the PC will be turning on/off.
But we have a function in the code to make it possible to play basically any song with the piezo. During the testing we used music from Mario and Star Wars, but decided that those songs took way too long to be practical in that situation.\
We divided the working, but everyone worked on the planning and assembly.\
The project also has the stand and the case for the PC.
The user can use the case without the stand, but it is advised to use the stand with the case, as it looks better and the lan port is easier to access.\
The stand is made of plywood and the case is made of MDF.

Markus worked most of the time on the board, but he also figured out how the motherboard works so that we could make the project work.
Niko and Atte worked on the Arduino and tested the components. They also simulated the prototypes on Tinkercad and worked on the board.
Veli-Matti made the paper prototypes, models and files for the laser cutter. He also worked the laser cutter.

Software used:\
Tinkercad, Inkscape, Blender, Arduino IDE\
Hardware used:\
CNC milling machine, laser cutter, soldering\

**3.3 Lessons learned**\
What did we learn?\
The biggest thing we learned during this course was how motherboard works and how to control PC externally. Other things we learned were milling a board, and laser cutting. We also had to learn how to use a transistor.

Some recommendations for others:\
If someone were to make this project, some recommendations are to make sure the components are on the right places, (especially the transistor) preferably use another sound sensor, as the one we used was a pretty difficult one to work with. It works in this project, but tuning it to be sensitive enough to actually work from a distance, but still have it not be sensitive enough to actually trigger from speech or just random noise, was quite difficult and time consuming. 
Otherwise the project was a fun one to do, but it requires a lot of precision and some things may vary depending on the laptop used. It is also essential to figure out how the pins work in the laptop and how to dismantle the laptop without breaking it.\
Some ideas we got during this project was to make a same kind of system, but with the ability to control the volume of the PC with the Arduino. Unfortunately we didn't have enough time to make that kind of system for this project, but maybe we will make that addition later.
