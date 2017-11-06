Welcome to the ML_modules wiki!

![](https://github.com/martin-lueders/ML_modules/blob/master/images/ML_modules.png)

Currently available modules:

* "h-bar": \
\
A simple dual chromatic (i.e. semitone) quantizer. The "Amount" control determines how much of the difference to the quantized signal is added back. At middle (default) position, only the quantized signal gets through. At fully clockwise. the original signal goes though, and at counter-clockwise the difference is actually subtracted, turning the deviation into the other direction. 

* Quantum: \
\
A scale quantizer. When the voltage reaches a "allowed" note, the output is updated to the quantized value for this note.
Which notes are allowed depends on the selection of notes on the scale buttons, as well as the "Transpose" input.
This "Transpose" input does not transpose the output voltage, but transposes the scale to the base note, corresponding to the "Transpose" input voltage.\
The "Gate" output goes high whenever the voltage is in an allowed range. The "Trigger" output fires when the output voltage changes.\
Allowed Semitones also can be toggled by using feeding a 1 V/Oct CV to the "Note" input and sending a pulse to "Toggle". Please, be aware that this "Note" CV input is absolute: You toggle the note you play, which might not correspond to the note in the scale, as the scale can be transposed (see above).

* Trigger Buffer: \
\
The dual trigger buffer has two channels with two inputs ("Arm", "In") and an output ("Out"). If the system is not armed, trigger signals on "In" will not be passed to "Out". A trigger pulse on the "Arm" input arms the system. When the system is armed, a trigger pulse on "In" will be passed to "Out" and the system will be disarmed.\
The second channel works the same way, but both inputs are individually normalled to the first channel, if not connected. 

* Sequential Switches : \
see [here](https://github.com/martin-lueders/ML_modules/wiki/Sequential-Switches)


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
