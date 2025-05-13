# ForeFlight-Shirley Bridge

A bridge application that connects flight simulators using the ForeFlight Protocol to the Shirley protocol for flight instruments.

Fly Shirley - AI Copilot, Trainer and Assistant (https://airplane.team/)

## Overview

This application allows any flight simulator that supports ForeFlight's UDP protocol to connect to Shirley-compatible flight instruments. It acts as a protocol converter and data bridge between the two systems.

It was developed to be used with Aerofly FS4 Flight Simulator from IPACS (TM).

## Features

- Receives UDP data packets from flight simulators (on port 49002) using ForeFlight's protocol
- Hosts a WebSocket server (on port 2992) using Shirley's protocol
- Performs all necessary unit conversions (meters to feet, m/s to knots, etc.)
- Provides both a GUI mode and CLI mode for operation
- Real-time display of flight data in the GUI

## Requirements

- Python 3.7 or higher
- Required packages:
  - `asyncio`
  - `websockets`
  - `tkinter` (for GUI mode)

## Installation

1. Clone this repository
2. Install the required dependencies:
```
pip install websockets
```
Note: Tkinter is usually included with Python installation.

## Usage

### GUI Mode (Default)

Run the application with:

```
python ForeFlight-Shirley-Bridge.py
```

### CLI Mode

Run the application in command-line interface mode:

```
python ForeFlight-Shirley-Bridge.py --cli
```

## Protocol Details

### ForeFlight Input Format

The bridge expects ForeFlight-compatible UDP packets on port 49002:

- **XGPS**: `XGPS<sim_name>,<longitude>,<latitude>,<altitude_msl_meters>,<track_true_north>,<groundspeed_m/s>`
- **XATT**: `XATT<sim_name>,<true_heading>,<pitch_degrees>,<roll_degrees>`

Reference: [ForeFlight Connect API](https://support.foreflight.com/hc/en-us/articles/204115005)

### Shirley Output Format

Data is served via WebSocket (`ws://0.0.0.0:2992/api/v1`) in JSON format:

```json
{
  "position": {
    "latitudeDeg": float,
    "longitudeDeg": float,
    "mslAltitudeFt": float,
    "gpsGroundSpeedKts": float
  },
  "attitude": {
    "rollAngleDegRight": float,
    "pitchAngleDegUp": float,
    "trueHeadingDeg": float
  }
}
```
Reference: [Sim Interface - Airplane-Team FlyShirley](https://github.com/Airplane-Team/sim-interface)

## License

This software is released under the MIT License.
See the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Author

Copyright (c) 2025 Juan Luis Gabriel 
