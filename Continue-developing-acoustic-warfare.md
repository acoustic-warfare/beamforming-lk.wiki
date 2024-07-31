Here are some tips and tricks for future developers of acoustic warfare. 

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

### `WaraPS/` - MQTT API for control and sensor output 

### `algorithms/`

### `audio/`

### `awcu/` - Acoustic Warfare Control Unit

### `awpu/` - Acoustic Warfare Processing Unit

### `dsp/` - Digital Signal Processing

### `fpga/` 

### `geometry/`




