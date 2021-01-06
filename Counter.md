![](https://github.com/martin-lueders/ML_modules/blob/v1/images/Counter.png)

Simple trigger counter. The Length dial sets the number of triggers to count and pass on. If a connection is plugged into the Length CV, the knob value is multiplied by (CV/10V). The counter is activated by a pulse on START IN. When the counter is active, gate pulses on IN are passed to OUT as long as the number of pulses has not reached LENGTH. \
If LENGTH has reached, the next pulse on IN will generate a pulse on STOP OUT, which can be used to start another counter. sequencer, or even restart the counter itself.\
The START OUT simply passes through the START IN pulse, and STOP IN can be used to stop the counter before it has reached the set number of pulses.

