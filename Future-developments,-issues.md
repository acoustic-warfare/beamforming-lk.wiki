Here are things that may need further development.

# AW Control Unit
As of writing, the triangulation is not particularly good :chart_with_downwards_trend:. The same algorithm that is used in the `TargetHandler` has been replicated in the [math toolbox](https://github.com/acoustic-warfare/beamforming-lk/blob/main/math_toolbox/triangulate_track.py). To use this, set the `debugLogging_` member variable to `true` while running the target handler, this will generate a human readable file to use in python and easily visualize the tracking via matploblib.

Experiment with parameters such as track drop time and target acquiring sensitivity to try to get a smooth, human readable target display over time.

# Target Handler and Triangulation
Currently, the triangulation is only active for establishing a position based on two incoming vectors. Meaning it can only take two FPGAs into consideration and is dependent on different hard coded values, see [example](https://github.com/acoustic-warfare/beamforming-lk/wiki/Continue-developing-acoustic-warfare#target_handler). Further development is needed to expand and generalize the functionality.

# WARA PS
For further developments regarding the WARA PS integration of the project, read [WARA PS Integration](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration#further-development).