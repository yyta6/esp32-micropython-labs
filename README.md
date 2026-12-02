# 01 - LED Blink (GPIO Output)

## Hardware
- 30-pin ESP32 development board (CP2102, USB-C)
- 830-point breadboard
- 5mm LED (anode to resistor side, cathode to GND)
- 220-ohm current-limiting resistor
- Jumper wires

## Circuit Path
`D25 (GPIO 25)` -> `220-ohm resistor` -> `LED Anode (+)` -> `LED Cathode (-)` -> `GND`

## What I Learned
- Configured a GPIO pin as a digital output (`Pin.OUT`) in MicroPython.
- Used a series resistor to limit current safely and checked LED polarity before powering on.
