### Assumptions (subject to change)
- Ventilator control circuits consist of an Arduino Uno board or equivalent.
- The Raspberry Pi will communicate with the Arduino over USB Serial. We need to confirm with each ventilator manufacturer that they are not already using USB serial for output. If they are then we will need to find another way to communicate with the Arduino 

### Our Goal 
We need to write an Arduino library to respond to requests from the Raspberry Pi over a serial port via a standard language, similar to the system used for 3D printers, for example: [Reprap G-Code](https://reprap.org/wiki/G-code) and [G-code Marlin Firmware](https://github.com/MarlinFirmware/Marlin/blob/2.0.x/Marlin/src/gcode/gcode.cpp).

### Proposed Concept:
Request from Raspberry Pi to Arduino (over serial) to get ventilator stats:
```
M2001
```
Response from Arduino to Raspberry Pi (over serial):
```
ok tidalVolume:635 respiratoryRate:16 ieRatio:1 peakInspiratoryPressure:79 peep:8
```
### Serial Library
The prototype currently uses the built-in [Arduino Serial Library](https://www.arduino.cc/reference/en/language/functions/communication/serial/). We need to investigate the reliability of this library. We may need to write our own serial communication library, similar to that in the [Marlin firmware](https://github.com/MarlinFirmware/Marlin/tree/2.0.x/Marlin/src/core).
