Here are some tips and tricks for future developers of acoustic warfare. 

# Extra set up

# Offline usage
As mentioned in the [getting started](https://github.com/acoustic-warfare/beamforming-lk/wiki/Getting-started) page, you may not always want to run live with arrays and FPGAs connected, since it can be a hassle to set up. Instead .pcap files can be recorded with the help of [Wireshark](https://www.cherryservers.com/blog/install-wireshark-ubuntu) and replayed with [udpreplay](https://github.com/acoustic-warfare/beamforming-lk/blob/main/udp/README.md#udp-replaying). Meaning, record once with FPGA and array, replay thousands.

Connect an ethernet cable from your computer to "itself". Hopefully you are using a docking station (docka): set one end of the cable directly in your computer and the other in the docking station.
Set your wired settings with the IPv4 address 10.0.0.1, netmask 255.255.255.0 and gateway 192.168.1.2.

<img src="https://github.com/user-attachments/assets/5533fd7f-2631-4e08-8624-a2d5cd5fa624"  width="40%" height="30%">

Start the program as normal in one terminal window, in another start udpreplay and watch the magic unfold!

# WaraPS
Add an environment file with the WaraPS credentials (MQTT_USERNAME + MQTT_PASSWORD), which is needed for `aw_control_unit` to create a connection to the API. 

The audio processing and heatmap representation is able to run even without these credentials. 

If relevant, continue reading about [WaraPS integration](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration).

# Directory structure
* `boot/`: Contains boot-related files for booting the FPGAs, including Docker configurations and TFTP files.
* `CMakeFiles/`: Auto-generated files by CMake.
* `CMakeLists.txt`: Configuration file for CMake builds.
* `config.py` / `config.yaml` : Configuration files for the project. Edits made here are translated into a `config.h` file in src.
* `Dockerfile`: Docker build file.
* `Doxyfile`: Configuration file for Doxygen documentation.
* `matlab/`: Matlab scripts for processing.
* `module/`: Python module with source files and dependencies.
* `scripts/`: Utility scripts used in the project.
* `src/`: Source code of the project, divided into subdirectories by functionality.
* `start.sh`: Shell script to start the application.
* `tests/`: Unit tests and test scripts for the project **- not active.**
* `udp/`: Contains UDP-related files, including recorded data and scripts.

## Src subdirectories

### `algorithms/`

### `audio/`
`audio_wrapper.cpp` manages real time audio playing as well as MP3 and Wav recording. With Port Audio and the `audioCallback()` function reads the incoming audio data from the pipeline and writes it output buffers where Pulse Audio (and ALSA) plays the sound on your computer. The second output buffer is used by the MP3 and Wav file encoders to fill them. 

If you are running the Docker container all configurations to the audio hardware for your computer should be set up. If issues arise where no sound plays or the audio sounds like a robot, you might need to adjust the `daemon.conf` and/or replacing your `etc/pulse/daemon.conf` with settings supporting your machine. `default-sample-rate = 48828` should always set as this is the sampling frequency of the arrays.

### `aw_control_unit/`
Acoustic Warfare Control Unit.

The AWCU is a high-level (in the abstraction sense, it's not very complex) control unit able to handle multiple AWPUS (AW Processing Units) simultaneously and processing their data for triangulation and visualization.

To run the unit, simply create a new `AWControlUnit` object and call `awcu.Start()`.

#### WARA PS Integration
Optionally, the AWCU supports WARA PS MQTT Integration, see [the wiki page](https://github.com/acoustic-warfare/beamforming-lk/wiki/WARA-PS-Integration) for more info.

#### Triangulation
The AWCU Uses a `TargetHandler` to triangulate and track possible targets using a basic [track algorithm.](https://en.wikipedia.org/wiki/Track_algorithm#Non-Doppler) The `TargetHandler` can both display tracking info in the terminal and as a standalone WARA PS Agent. See `src/target_handler/target_handler.cpp` and `src/target_handler/triangulate.cpp` for more information about the triangulation process.

The control unit is the bridge, controller, of the audio processing (more described under aw_processing_unit) and the WaraPS/GPS system. It creates a WaraPS client and connects a GPS to enable data publishing, which occurs in its own thread. It also creates and starts processing units which begin the data gathering and audio processing, as well as begin audio recording for the sound player.

It continues running until 'q' is pressed on the drawn heatmap.  

### `aw_processing_unit/`
Acoustic Warfare Processing Unit.

### `dsp/`
Digital Signal Processing.

### `fpga/` 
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

## Basic flowchart
<p align="center">
  <img width="800" height="400" src="https://github.com/acoustic-warfare/beamforming-lk/blob/main/media/general_bf_flowchart.png">
</p>  

# Sampling
If you need to edit the sampling of audio data, continue the development from the [FPGA-sampling](https://github.com/acoustic-warfare/FPGA-sampling) repo.




