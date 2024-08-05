# WARA PS - Ljudkriget Integration
[WARA Public Safety](https://wasp-sweden.org/industrial-cooperation/research-arenas/wara-ps-public-safety/) is a public safety network prototype for managing multiple autonomous agents for information gatherering via air, land and sea.

Acoustic Warfare/Ljudkriget has a built-in WARA PS integration via the [MQTT Agent](https://github.com/acoustic-warfare/WARA-PS-MQTT-Agent) library, written by yours truly. The agent continually publishes sensor data such as current heading, gps position and possible target coordinates. For more information regarding the agent and how it works see the linked github repo.

## Setup

The WARA PS part of the project is built into the AW Control Unit and requires the following libraries + hardware to run:

PS. If you are running the Docker container of this repo (beamforming-lk) project, all MQTT agent and GPS prerequisites will be automatically up. 

PPS. The audio processing and heatmap representation is able to run even without WARA PS credentials or prerequsites. 

### GPS
A GPS Dongle and the [GPSD](https://gpsd.io/) C++ library is required to get the current long/lat coordinates. See the [install](https://gpsd.io/#install) part of their documentation for setup instructions.

### MQTT Agent
See the agent [github repo](https://github.com/acoustic-warfare/WARA-PS-MQTT-Agent) for installation instructions. 

To be able to connect with the agent, supply the correct MQTT Address, username and password via `.env` (MQTT_USERNAME + MQTT_PASSWORD) or other means (don't push them to github!) and start the client. 

If the agent manages to connect to WARA PS it should automatically start publishing the gps data via MQTT and display as an agent in the [WARA PS Arena](https://2022.arena.waraps.org/)

## Further development
The MQTT Part of the project is isolated to the AW Control Unit and not mandatory for the basic functions of ljudkriget. The agent supports implementing new tasks and commands via callbacks to be able to, for example:
- Start/Stop video streaming
- Start/Stop target tracking
- Focus the beamformer in a specific heading
- Focus the beamforming on a specific frequency
- Other fun stuff!

I couldn't really motivate implementing any of the existing commands from the [WARA PS Api](https://api.docs.waraps.org/#/) but if anything in particular is requested from you it shouldn't be too hard to implement, see the [`SetCommandCallback`](https://github.com/acoustic-warfare/WARA-PS-MQTT-Agent/blob/0bd637843394bc9596bacdb40f8e7f1eba0fbab8/src/wara_ps_client.cc#L180-L188) and [`CreateTask`](https://github.com/acoustic-warfare/WARA-PS-MQTT-Agent/blob/0bd637843394bc9596bacdb40f8e7f1eba0fbab8/src/wara_ps_client.cc#L190-L196) parts of the WARA PS Mqtt-agent for further information.