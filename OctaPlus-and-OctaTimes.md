OctaPlus and OctaTimes are two simple utility modules.

![OctaPlus and OctaTimes screenshot](https://github.com/martin-lueders/ML_modules/blob/master/images/OctaPlus_OctaTimes.png)

OctaPlus adds the signals from inputs A and B. Inputs of the lower rows are normalled to the corresponding input above.

OctaTimes multiplies the signals from A and B. For column A, inputs are normalled to 0, while column B is normalled to the input above. OctaTimes has a global 'Scale' switch, which determines whether the output is divided by 10 (only attenuation possible) or directly the product of A*B, which is then clamped to the range of (-12V, 12V). 

In addition, OctaTimes has a SUM output, which sums all above Out signals. With this, it can be used as simple mixer.

