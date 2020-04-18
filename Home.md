Welcome to the ML_modules wiki!

![](https://github.com/martin-lueders/ML_modules/blob/v1/images/ML_modules.png)

Currently available modules:

* Cloner: \
\
Takes a monophonic input (or the sum of the channels) and clones it to N polyphonic channels.\
The number of channels is determined by the knob, if no cable is connected to 'Channels'. If a cable is connected and carries a monophonic signal, the number of channels is 2*V, e.g. 5V -> 10 channels. If the a polyphonic cable is connected, the number of output channels equals the number of those in the 'channels' input. 

* [Quantizers](https://github.com/martin-lueders/ML_modules/wiki/Quantizers):  **"h-bar"** and **Quantum** 


* Trigger Buffer: \
\
The dual trigger buffer has two channels with two inputs ("Arm", "In") and an output ("Out"). If the system is not armed, trigger signals on "In" will not be passed to "Out". A trigger pulse on the "Arm" input arms the system. When the system is armed, a trigger pulse on "In" will be passed to "Out" and the system will be disarmed.\
The second channel works the same way, but both inputs are individually normalled to the first channel, if not connected. 

* [Sequential Switches](https://github.com/martin-lueders/ML_modules/wiki/Sequential-Switches)


* Shift Register: \
\
This is a simple sample & hold combined with a shift register. When a pulse is registered at the trigger ("Trg") input all voltages at the out ports are shifted to the next out port and the current voltage at "In" is held in the first output.

* FreeVerb: \
\
VCV port of the well-known Freeverb by Jezar at Dreampoint.
Note: The outputs are the wet signal only, and at full stereo separation. 
 
* Sum: \
\
Simple 8-in 1-out summer (unity mixer).

* Sum Mk II: \
\
8-in 1-out summer with polarity switch per input (unity mixer).

* Constants: \
\
This simple module just creates reference voltages corresponding to plus (right column) and minus (left column) voltages corresponding to 1, 2, 3, 4, 5, 7, and 12 semitone intervals respectively.

* Counter: \
\
Simple trigger counter. The Length dial sets the number of triggers to count and pass on. If a connection is plugged into the Length CV, the knob value is multiplied by (CV/10V). The counter is activated by a pulse on START IN. When the counter is active, gate pulses on IN are passed to OUT as long as the number of pulses has not reached LENGTH. \
If LENGTH has reached, the next pulse on IN will generate a pulse on STOP OUT, which can be used to start another counter. sequencer, or even restart the counter itself.\
The START OUT simply passes through the START IN pulse, and STOP IN can be used to stop the counter before it has reached the set number of pulses.

* Trigger delay:
\
This module is a simple dual trigger delay with controllable delay time and pulse length.

* [OctaPlus and OctaTimes](https://github.com/martin-lueders/ML_modules/wiki/OctaPlus-and-OctaTimes)

* [PolyArp](https://github.com/martin-lueders/ML_modules/wiki/PolyArp)

* PolySplitter:
\
A simply module to split polyphonic signals into two cables, one carrying the first N channels, and the other the remaining channels. This module is in particular meant as a tool for the PolyArp, in order to send groups of channels to different voices.
