Here are some tips and tricks for future developers of acoustic warfare. 

# Extra set up
### WaraPS
If relevant, continue reading about [WaraPS integration](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration).

### Beamformer flags
When running ./beamformer certain flags need to be added. This section will describe a bit about important combinations and purposes. 

```
Usage: ./beamformer [--help] [--version] [--camera VAR] [--ip-address VAR] [--audio VAR] [--mimo] [--record] [--mimo-res VAR] [--tracking] [--verbose] [--fov VAR] [--fps] [--logo] [--debug] [--port VAR]... [--wara-ps] [--miso]

Optional arguments:
  -h, --help     shows help message and exits 
  -v, --version  prints version information and exits 
  --camera       Camera option, default is false [nargs=0..1] [default: "false"]
  --ip-address   IP address [nargs=0..1] [default: "10.0.0.1"]
  --audio        Audio option, port nr [nargs=0..1] [default: 0]
  --mimo         MIMO option 
  --mimo-res     MIMO Resolution [nargs=0..1] [default: 100]
  --tracking     Tracking option 
  --verbose      Program output 
  --fov          Field of view [nargs=0..1] [default: 180]
  --fps          Program FPS 
  --logo         Use logo 
  --debug        Debug mode 
  --port         PORT numbers [may be repeated]
  --wara-ps      Use WARA PS 
  --miso         MISO Mode, needs to be combined with --audio 'portnr' 
```

#### --camera
A camera is run by describing where the camera hardware is connected on the machine. Its usually /dev/videoX where X is a number. Acoustic Warfare should have access to a USB attachable camera.
 
=> `--camera /dev/video0`

#### --ip-address
The IP address for the receiving machine. Default is set to 10.0.0.1 which can be set in your machine's wired settings, read more [here](https://github.com/acoustic-warfare/beamforming-lk/wiki/Tips-for-developers#offline-usage). Meaning if you are ok with running IP 10.0.0.1 the the flag --ip-address does not need to be added, otherwise --ip-address 127.0.0.1, for example.

#### --audio
The audio flag lets you play realtime audio and record audio files (MP3 and Wav). It needs to be accompanied with a port number to establish from which awpu data to play sound from. The program can only have one audio output.

=> `--audio 21875`

#### --mimo, --tracking, --miso
Add the specific flags depending on what you which algorithms you want to run. All can be run simultaneously as well as independent. The miso flag needs to be followed by the audio flag and a port nr, to only have one output.Its recommenced to run with the MIMO algorithm as well to understand where to interact.

=> `--mimo --miso --audio 21875`

If wished the mimo-res flag can be used to change the resolution for the MIMO, the default is 100.

=> `--mimo --mimo-res 200`

#### --fov
The field of view flag can be changed if wished, default is 180 degrees (all in front of the arrays). If 180 degrees is desired nothing needs to be done, else:

=> `--fov 63`

#### --logo
If you have a nice logo, add it to the build directory and add the flag. It will display at the top of the generated heatmap.

#### --fps
If wanting to see the computed frames per second, just add this flag.

#### --port
One of the most important flags. Need to be added to establish a connection with the arrays. Multiple ports can be added by having multiple flags. They should be added in the order of your physical setup. 

=> `--port 21875 --port 21876`

#### --wara-ps
If you want to establish a connection to WARA PS with a GPS, add this flag. 


# Directory structure
* `boot/`: Contains boot-related files for booting the FPGAs, including Docker configurations and TFTP files.
* `CMakeFiles/`: Auto-generated files by CMake.
* `CMakeLists.txt`: Configuration file for CMake builds.
* `Dockerfile`: Docker build file.
* `Doxyfile`: Configuration file for Doxygen documentation.
* `matlab/`: Matlab scripts for processing.
* `src/`: Source code of the project, divided into subdirectories by functionality.
* `start.sh`: Shell script to start the application.
* `tests/`: Unit tests and test scripts for the project **- not active.**
* `udp/`: Contains UDP-related files, including recorded data and scripts.


## Src subdirectories

### `audio/`
`audio_wrapper.cpp` manages real time audio playing as well as MP3 and Wav recording. With Port Audio and the `audioCallback()` function reads the incoming audio data from the pipeline and writes it output buffers where Pulse Audio (and ALSA) plays the sound on your computer. The second output buffer is used by the MP3 and Wav file encoders to fill them. 

If you are running the Docker container all configurations to the audio hardware for your computer should be set up. If issues arise where no sound plays or the audio sounds like a robot, you might need to adjust the `daemon.conf` and/or replacing your `etc/pulse/daemon.conf` with settings supporting your machine. `default-sample-rate = 48828` should always set as this is the sampling frequency of the arrays.


### `aw_control_unit/`
Acoustic Warfare Control Unit.

The AWCU is a high-level (in the abstraction sense, it's not very complex) control unit able to handle multiple AWPUS (AW Processing Units) simultaneously and processing their data for triangulation and visualization.

To run the unit, simply create a new `AWControlUnit` object and call `awcu.Start()`.

The control unit is the bridge, controller, of the audio processing (more described under aw_processing_unit) and the WaraPS/GPS system. It creates a WaraPS client and connects a GPS to enable data publishing, which occurs in its own thread. It also creates and starts processing units which begin the data gathering and audio processing, as well as begin audio recording for the sound player.

It continues running until 'q' is pressed on the drawn heatmap.  

#### WARA PS Integration
Optionally, the AWCU supports WARA PS MQTT Integration, see [the wiki page](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration) for more info.

### `aw_processing_unit/`
Acoustic Warfare Processing Unit.

An AWPU is the manager of receiving data from the arrays and each worker connected to digital signal processing tasks, such as MIMO and Gradient Ascent. It sets up antennas and real-time audio playback and recording.

The AWPU also sets up visual heatmaps representing the processed audio data.

`aw_processing_unit.cpp` also controls antenna calibration, which means the audio data gets compensations to even it out based on power levels. Remember that the correction is only valid for what is in the buffers this is not an absolute measure and should be used accordingly.

### `dsp/`
Digital signal processing.

The subdirectory dsp contains the classes and methods that beamform, MIMO for example, sweeps across different angles and beamforms in that direction. The subdirectory also contains algorithms that aim to find local peaks like PSO and gradient_ascend. 

#### Detection
The system utilizes delay and sum beamforming to search for signals. This sweeps across a spherical domain around each antenna array. Once detected based on a metric of amplitude, angle error and more the seeker dispatch a tracker for that search area and the seeker is moved elsewhere.

To prevent seekers from congesting and convering in different areas, they are moved at regular intervals.

#### Tracking
Once a tracker has been dispatched to a search area, its initial search logic will remain however it will report further back in the signal chain. 

#### TODO: MIMO 

#### TODO: MISO
When running the MISO algorithm (with the MIMO) you can interact with the heatmap. By pressing the audio sources the sound becomes clearer. When pressing on a non audio source the sound will seem fainter. This is the result of the MISO algorithm. 

#### Filters
The project also provides filters that can be used with the audio processing. There are two main goals with the filters used right now, one is to delay the signal with as high definition as possible and the other is to try to isolate the frequencies of interest. The delay filters are windowed sinc fractional delay filters which can be read about here https://www.dsprelated.com/showarticle/1327.php . The filters are designed to be used in real time, which limits how computationally expensive they can be. One thing to keep in mind regarding the filters is that the phase of the signals are what is making beamforming possible, therefore our implementation only includes FIR filters as of now to ensure linear phase. See the page Future developments, issues for ideas to further develop the DSP.


### `fpga/` 
Field Programmable Gate Array.

The fpga subdirectory contains all communication with the arrays and its incoming data.

`receiver.cpp` sets and binds a port for the incoming UPD packets. It's important that the port nr sent from the FPGA is identical to what is bound in the receiver. The port nr from the FPGA depends on the set ID of it. Read more about how to set the ID in the [FPGA-sampling](https://github.com/acoustic-warfare/FPGA-sampling/wiki/User-Manual#connecting-the-hardware) repo, in short: IDs 0-3 corresponds to port 21875-78. `receiver.cpp` also handles the continuous receiving of messages (UDP packets) and sets them into a `message` struct, consisting of all data received:
```cpp
typedef struct __attribute__((__packed__)) _msg {
    uint16_t frequency;
    uint8_t n_arrays;
    uint8_t version;
    uint32_t counter;
    int32_t stream[MAX_N_SENSORS];
} message;
```

`pipeline.cpp` sets up and manages the connection with the FPGA. It makes sure that data is continuously read and written into a ring buffer stream. It has control functions like `barrier()` for you to use to make sure to only read from the pipeline when new data has been added. The reading and writing incoming data to the ring buffer is done in a thread. 

`streams.hpp` is the ring buffer manager. 


### `geometry/`
The `geometry` sub directory contains utilities regarding manipulation of coordinates and arrays. It also contains a Kalman filter to predict the state.


### `target_handler/`
Multi-fpga source triangulation and WARA PS-communication and rendering of located position.

The AWCU Uses a `TargetHandler` to triangulate and track possible targets using a basic [track algorithm.](https://en.wikipedia.org/wiki/Track_algorithm#Non-Doppler) The `TargetHandler` can both display tracking info in the terminal and as a standalone WARA PS Agent. 

`targethandler.cpp` and `triangulate.cpp` takes **two** active AWPUs as inputs and classifies the targets provided. A triangulation is performed on the computed angles of the incoming audio relative the array to estimate a lat/lng/alt position of the incoming audio data.

When adding and starting AWPUs to the targetHandler (currently line 44-46 in `src/aw_control_unit.cpp`),
```cpp
targetHandler_.AddAWPU(&awpu1, {1, 0, 0})    //1 = Distance of arrays relative GPS dongle, IMPORTANT!
            .AddAWPU(&awpu2, {-1, 0, 0})     //-1 = Distance of arrays relative GPS dongle, IMPORTANT!
            .Start();
```
the second argument contains the arrays position relative the GPS dongle. It's currently set to {1, 0, 0} for awpu1 and {-1, 0, 0} for awpu 2. This means the first array is positioned 1 meter to the right of the GPS and the second array is 1 meter to the left. 


## Basic flowchart
<p align="center">
  <img width="800" height="380" src="https://github.com/acoustic-warfare/beamforming-lk/blob/main/media/general_bf_flowchart.png">
</p>  

# Sampling
If you need to edit the sampling of audio data, continue the development from the [FPGA-sampling](https://github.com/acoustic-warfare/FPGA-sampling) repo.




