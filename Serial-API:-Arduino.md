### Overview
* Ventilator control circuits typically consist of an Arduino Uno board or equivalent. Some ventilators use a PIC or Raspberry Pi Controller.
* In order to enable to enable the ventilator (which may or may not have wifi/ethernet) to communicate with our central monitoring application, we use a separate Raspberry Pi to serve as an API endpoint for the ventilator (see [Architecture Overview](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/Architecture-Overview)).
* This separate Raspberry Pi communicates with the ventilator over USB Serial. In the event that the ventilator does not have an open USB serial.
* We provide a C++ library called [OpenMonitor](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino) (to be installed on the Ventilator) to transmit data over USB serial connection to our separate Raspberry Pi. This Raspberry Pi serves as an API endpoint, which is polled at periodic intervals by the central monitoring application.

### Installation:
1. Copy over the OpenMonitor.cpp and OpenMonitor.h files from the [Github Repo](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino) into your working directory
2. Include the OpenMonitor header file: `#include "OpenMonitor.h"`

### Usage
Instruct your application to send ventilator stats at regular intervals using the omUpdateVentilatorData function:
   `omUpdateVentilatorData(ieRatio, peakInspiratoryPressure, tidalVolume, respiratoryRate, peep)`

### Addtional Ventilator Integration Needs
#### I need to send additional data to the central monitoring application
We can update our `omUpdateVentilatorData` to accept additional data. Submit an issue in the [Github Repo](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino). Also feel free to submit a pull request.
#### My ventilator control circuit not have an open USB serial port
Our Raspberry Pi can also accept your ventilator data via SPI, I2C, UART, or 232-TTL (via an inexpensive adapter cable). Submit an issue in the [Github Repo](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino). 
#### I have additional integration needs with my ventilator
We're happy to help. Submit an issue in the [Github Repo](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino). 

Priority for integration will be given to ventilator teams who are closest to production.
