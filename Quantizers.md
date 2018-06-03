## h-bar

![Quantizer](https://github.com/martin-lueders/ML_modules/blob/master/images/Quantizer.png)

A simple dual chromatic (i.e. semitone) quantizer. The "Amount" control determines how much of the difference to the quantized signal is added back. At middle (default) position, only the quantized signal gets through. At fully clockwise. the original signal goes though, and at counter-clockwise the difference is actually subtracted, turning the deviation into the other direction.

## Quantum

![Quantum](https://github.com/martin-lueders/ML_modules/blob/master/images/Quantum.png)

A scale quantizer. When the voltage reaches a "allowed" note, the output is updated to the quantized value for this note. Which notes are allowed depends on the selection of notes on the scale buttons, as well as the "Transpose" input. This "Transpose" input does not transpose the output voltage, but transposes the scale to the base note, corresponding to the "Transpose" input voltage.
The "Gate" output goes high whenever the voltage is in an allowed range. The "Trigger" output fires when the output voltage changes.
Allowed Semitones also can be toggled by using feeding a 1 V/Oct CV to the "Note" input and sending a pulse to "Toggle". Please, be aware that this "Note" CV input is absolute: You toggle the note you play, which might not correspond to the note in the scale, as the scale can be transposed (see above).

