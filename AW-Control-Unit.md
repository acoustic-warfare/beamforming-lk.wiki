# Acoustic Warfare Control Unit
The AWCU is a high-level (in the abstraction sense, it's not very complex) control unit able to handle multiple AWPUS (AW Processing Units) simultaneously and processing their data for triangulation and visualization.

To run the unit, simply create a new `AWControlUnit` object and call `awcu.Start()`.

## WARA PS Integration
Optionally, the AWCU supports WARA PS MQTT Integration, see [the wiki page](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration) for more info.

## Triangulation
The AWCU Uses a `TargetHandler` to triangulate and track possible targets using a basic [track algorithm.](https://en.wikipedia.org/wiki/Track_algorithm#Non-Doppler) The `TargetHandler` can both display tracking info in the terminal and as a standalone WARA PS Agent. See `src/target_handler/target_handler.cpp` and `src/target_handler/triangulate.cpp` for more information about the triangulation process.

## Further development
As of writing, the triangulation is not particularly good. :chart_with_downwards_trend:  The same algorithm that is used in the `TargetHandler` has been replicated in the [math toolbox](https://github.com/acoustic-warfare/beamforming-lk/blob/main/math_toolbox/triangulate_track.py). To use this, set the `debugLogging_` member variable to `true` while running the target handler, this will generate a human readable file to use in python and easily visualize the tracking via matploblib.

Experiment with parameters such as track drop time and target acquiring sensitivity to try to get a smooth, human readable target display over time.
