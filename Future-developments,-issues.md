Here are things that may need further development.

# AW Control Unit
As of writing, the triangulation is not particularly good :chart_with_downwards_trend:. The same algorithm that is used in the `TargetHandler` has been replicated in the [math toolbox](https://github.com/acoustic-warfare/beamforming-lk/blob/main/math_toolbox/triangulate_track.py). To use this, set the `debugLogging_` member variable to `true` while running the target handler, this will generate a human readable file to use in python and easily visualize the tracking via matploblib.

Experiment with parameters such as track drop time and target acquiring sensitivity to try to get a smooth, human readable target display over time. 

A good first thing to look at is how the tracking algorithm should determine which track is the best target. Right now we use number of hits but we have found that this data is not too reliable and a better approach could instead be to use the total time that the two intersecting vectors have been alive for. This could reduce the risk of the tracker locking on noise and reflections. To test this start by changing what the target_handler saves in the Targets.txt file and then create some python script to simulate this.

# DSP 
## Calibration
The system tries detects sensors that do not emit any signals or sensors that emit signals that deviates too much from the norm and blacklists them further down in the chain. This is done during startup but might be checked agains a known source and saved for the future. 

It was also noticed that the level of reception for each microphone is not agnostic to angle of arrival (non-isotropic) the amount of correction required could be assumed to be radially equal. This might imply that a formula depending on `theta` could be used to correct the reception of the system.

One of the main challenges in the signal processing is how to handle reflections. If there were a method to discern what "sources" are likely reflections (emitted from the same source), a thought user would get a much clearer picture of the surrounding environment. As of writing this, a method based on the cross correlation between two signals as well as an FFT-based method is being explored. Though it may be computationally expensive and hard to execute in real time, assuming the relation between a source and a reflection (or vice versa) is x[n] = y[n-M], a smart method to estimate their similarity seems doable in real time. 

Another interesting feature to consider implementing would be to try and classify sources. A quick google on audio classification shows that there have been a surge in ML Audio classification to try and detect drones only using the sound they emit. This in combination with tracking would be very impressive, though probably quite challenging to implement. 

# Target Handler, Triangulation and Tracking
Currently, the triangulation is only active for establishing a position based on two incoming vectors. Meaning it can only take two FPGAs into consideration and is dependent on different hard coded values, see [example](https://github.com/acoustic-warfare/beamforming-lk/wiki/Continue-developing-acoustic-warfare#target_handler). Further development is needed to expand and generalize the functionality. Best case is to be able to have multiple arrays in more patterns than a line, for example. have 4 arrays in a square pattern to get a good resolution in both x and y axes. When having more than 2 arrays the linear algebra gets a lot more complicated since an intersection can be between 2, 3 or more vectors, creating some intersections that are more reliable since they involve more than 2 arrays. If there are 3 arrays that are working properly the tracking should get a lot better since we can get a better understanding on which data is good. 

To clarify:
4 arrays could be used in both a square pattern and all on a line like this:
Square pattern             |  All on a line
:-------------------------:|:-------------------------:
<img src="https://github.com/acoustic-warfare/beamforming-lk/blob/main/media/4_arrays_triangulate_square.png" width=60% height=60%> | <img src="https://github.com/acoustic-warfare/beamforming-lk/blob/main/media/4_arrays_triangulate_line.png" width=60% height=60%>


All arrays on a line will give better resolution in the horizontal direction while the square pattern gives equal resolution in the horizontal and vertical direction. 

# Audio

### General
Currently the Audio is not working reliably. It seems to only work on certain computers and can be hardware dependent. I could be because of machine specific configurations for the audio devices that need to be adjusted (more than daemon.conf).

### MISO
The audio playback with the MISO algorithm can be improved. The audio does not sound as good as only running playback, meaning running with argument `--audio 21875` sound better than running the MISO `--miso --audio 21875`. I probably occurs when transferring the data from the algorithm to the audio hardware, but needs to be investigated further.

# WARA PS
For further developments regarding the WARA PS integration of the project, read [WARA PS Integration](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration#further-development).


 