# Raspberry Pi Pico W 4-Digit 7-Segment (PIO)

## Project Overview
This project runs on a Raspberry Pi Pico W and drives a 4-digit 7-segment display using the RP2040 PIO peripheral. The firmware continuously increments a counter and renders it across all four digits.

The repository is organized for Pico SDK (C/C++) builds while preserving the provided program behavior.

## Features
- PIO-based control of a multiplexed 4-digit 7-segment display
- Numeric rendering (0-9 digit map)
- Incrementing counter updated every 200 ms
- USB serial startup banner for simulation/debug

## Hardware Requirements
- Raspberry Pi Pico W
- 4-digit 7-segment display (Wokwi `wokwi-7segment`)
- USB cable (for real hardware flashing)
- Optional: Wokwi simulator

See detailed wiring in [`docs/wiring.md`](docs/wiring.md).

## Repository Layout
- `src/main.cpp`: application entry point and display logic
- `src/segment.pio`: PIO assembly program source
- `include/`: optional project headers
- `docs/wiring.md`: pin mapping and wiring notes
- `docs/architecture.md`: software architecture and flow

## Setup Instructions (Pico W)
1. Install required tools:
   - CMake
   - ARM GCC (`gcc-arm-none-eabi`)
   - Build tools (`make`/`ninja`)
2. Clone and set up Pico SDK:
   ```bash
   git clone https://github.com/raspberrypi/pico-sdk
   export PICO_SDK_PATH=/path/to/pico-sdk
   ```
3. Build firmware:
   ```bash
   mkdir -p build
   cd build
   cmake ..
   cmake --build .
   ```

## Flashing Instructions
1. Hold **BOOTSEL** while plugging Pico W into USB.
2. The board mounts as a USB mass storage device.
3. Copy the generated `.uf2` file from `build/` to the mounted drive.
4. The board reboots automatically and starts the counter display.

## Wokwi Simulation Steps
1. Create/import a Wokwi Raspberry Pi Pico project.
2. Use the provided `diagram.json` wiring (or reproduce the mapping in `docs/wiring.md`).
3. Add project code (`src/main.cpp` and generated `segment.pio.h` via build flow).
4. Start simulation and open Serial Monitor:
   - Expect startup message: `Raspberry Pi Pico PIO 7-Segment Example`
   - Display should increment continuously.
