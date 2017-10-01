Welcome to the ML-modules wiki!

![](https://github.com/martin-lueders/ML-modules/blob/master/images/ML_modules.png)

Currently available modules:

* "h-bar": \
\
A simple dual chromatic (i.e. semitone) quantizer. The "Amount" control determines how much of the difference to the quantized signal is added back. At middle (default) position, only the quantized signal gets through. At fully clockwise. the original signal goes though, and at counter-clockwise the difference is actually subtracted, turning the deviation into the other direction. 

* Quantum: \
\
A scale quantizer. When the voltage reaches a "allowed" note, the output is updated to the quantized value for this note.
Which notes are allowed depends on the selection of notes on the scale buttons, as well as the "Transpose" input.
This "Transpose" input does not transpose the output voltage, but transposes the scale to the base note, corresponding to the "Transpose" input voltage.\
The "Gate" output goes high whenever the voltage is in an allowed range. The "Trigger" output fires when the output voltage changes.

* Trigger Buffer: \
\
The dual trigger buffer has two channels with two inputs ("Arm", "In") and an output ("Out"). If the system is not armed, trigger signals on "In" will not be passed to "Out". A trigger pulse on the "Arm" input arms the system. When the system is armed, a trigger pulse on "In" will be passed to "Out" and the system will be disarmed.\
The second channel works the same way, but both inputs are individually normalled to the first channel, if not connected. 


 
