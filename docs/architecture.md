# Software Architecture

## Code Structure

### `src/main.cpp`
Primary application module with Arduino-style function separation:
- `setup()` initializes stdio, prints startup banner, loads/starts PIO program.
- `displayNumber(uint value)` converts an integer into four 7-segment encoded bytes and writes packed output to the PIO state machine.
- `loop()` increments and displays a counter every 200 ms.
- `main()` calls `setup()` once, then runs `loop()` forever.

### `src/segment.pio`
PIO assembly source consumed by `pico_generate_pio_header(...)` during build.
The generated `segment.pio.h` provides:
- `segment_program`
- `segment_program_init(...)`

### `CMakeLists.txt`
Build orchestration:
- Initializes Pico SDK.
- Builds executable from `src/main.cpp`.
- Generates `segment.pio.h` from `src/segment.pio`.
- Links `pico_stdlib` + `hardware_pio`.
- Produces flashable UF2 and related outputs.

## Module Responsibilities
- **Application logic:** counter progression and digit encoding (`digits[]`, `displayNumber`).
- **Hardware abstraction:** RP2040 SDK (`pico/stdlib`, `hardware/pio`).
- **PIO program:** deterministic low-level display driving.

## Execution Flow
1. Boot enters `main()`.
2. `setup()` initializes I/O and PIO state machine.
3. Infinite loop:
   1. `displayNumber(i++)` packs 4 encoded digits into one 32-bit word.
   2. Push word to PIO TX FIFO with `pio_sm_put(...)`.
   3. Delay 200 ms.
4. Counter continues monotonically (wrap behavior depends on integer overflow).
