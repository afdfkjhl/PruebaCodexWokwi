# Wiring Reference

## Components (from `diagram.json`)
- 1x Raspberry Pi Pico (`wokwi-pi-pico`, compatible with Pico W pinout)
- 1x 4-digit 7-segment display (`wokwi-7segment`, `digits=4`)
- Serial monitor link on GP0/GP1

## GPIO Mapping

| Display Pin | Pico GPIO | Purpose |
|---|---:|---|
| A    | GP2  | Segment A data |
| B    | GP3  | Segment B data |
| C    | GP4  | Segment C data |
| D    | GP5  | Segment D data |
| E    | GP6  | Segment E data |
| F    | GP7  | Segment F data |
| G    | GP8  | Segment G data |
| DP   | GP9  | Decimal point data |
| DIG1 | GP10 | Digit select 1 |
| DIG2 | GP11 | Digit select 2 |
| DIG3 | GP12 | Digit select 3 |
| DIG4 | GP13 | Digit select 4 |

### Serial Monitor

| Pico GPIO | Destination |
|---|---|
| GP0 | Serial Monitor RX |
| GP1 | Serial Monitor TX |

## Connection Notes
- Segment outputs are arranged contiguously from GP2 to GP9.
- Digit-select outputs are arranged contiguously from GP10 to GP13.
- This contiguous layout matches the firmware constants:
  - `first_segment_pin = 2`
  - `first_digit_pin = 10`
- PIO uses these ranges to push packed segment/digit data efficiently.
