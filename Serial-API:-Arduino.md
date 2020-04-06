**Assumption:** Ventilator control circuits consist of an Arduino Uno board or equivalent. This assumption may change.

**Our Goal:** We need to write an Arduino library to respond to requests from the Raspberry Pi over a serial port via a standard language, similar to the system used for 3D printers, for example: [Reprap G-Code](https://reprap.org/wiki/G-code) and [G-code Marlin Firmware](https://github.com/MarlinFirmware/Marlin/blob/2.0.x/Marlin/src/gcode/gcode.cpp).

### Proposed Concept:
Request from Raspberry Pi to Arduino (over serial) to get ventilator stats:
```
M2001
```
Response from Arduino to Raspberry Pi (over serial):
```
ok tidalVolume:635 respiratoryRate:16 ieRatio:1 peakInspiratoryPressure:79 peep:8
```