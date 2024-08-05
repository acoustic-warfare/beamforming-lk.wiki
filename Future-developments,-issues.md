Here are things that may need further development.

# AW Control Unit
As of writing, the triangulation is not particularly good :chart_with_downwards_trend:. The same algorithm that is used in the `TargetHandler` has been replicated in the [math toolbox](https://github.com/acoustic-warfare/beamforming-lk/blob/main/math_toolbox/triangulate_track.py). To use this, set the `debugLogging_` member variable to `true` while running the target handler, this will generate a human readable file to use in python and easily visualize the tracking via matploblib.

Experiment with parameters such as track drop time and target acquiring sensitivity to try to get a smooth, human readable target display over time.

# Target Handler and Triangulation
Currently, the triangulation is only active for establishing a position based on two incoming vectors. Meaning it can only take two FPGAs into consideration and is dependent on different hard coded values, see [example](https://github.com/acoustic-warfare/beamforming-lk/wiki/Continue-developing-acoustic-warfare#target_handler). Further development is needed to expand and generalize the functionality.

# WARA PS
For further developments regarding the WARA PS integration of the project, read [WARA PS Integration](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration#further-development).

# DSP
One of the main challenges in the signal processing is how to handle reflections. If there were a method to discern what "sources" are likely reflections (emitted from the same source), a thought user would get a much clearer picture of the surrounding environment. As of writing this, a method based on the cross correlation between two signals as well as an FFT-based method is being explored. Though it may be computationally expensive and hard to execute in real time, assuming the relation between a source and a reflection (or vice versa) is x[n] = y[n-M], a smart method to estimate their similarity seems doable in real time. 

Another interesting feature to consider implementing would be to try and classify sources. A quick google on audio classification shows that there have been a surge in ML Audio classification to try and detect drones only using the sound they emit. This in combination with tracking would be very impressive, though probably quite challenging to implement. 

Another challenge in signal processing (which I am not sure is doable) would be to have analog filters before the FPGA-sampling. This would solve the problem of aliasing and would aid the overall filtering of the incoming signals. Though it is hard to know how much aliasing is causing problems, or if it's a good thing for beamforming.  
 