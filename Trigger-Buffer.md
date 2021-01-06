![](https://github.com/martin-lueders/ML_modules/blob/v1/images/TrigBuf.png)

The dual trigger buffer has two channels with two inputs ("Arm", "In") and an output ("Out"). If the system is not armed, trigger signals on "In" will not be passed to "Out". A trigger pulse on the "Arm" input arms the system. When the system is armed, a trigger pulse on "In" will be passed to "Out" and the system will be disarmed.\
The second channel works the same way, but both inputs are individually normalled to the first channel, if not connected. 
