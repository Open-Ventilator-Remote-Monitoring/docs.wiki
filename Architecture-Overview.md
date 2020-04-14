### Stack Layers
* Cloud Server - Ruby on Rails
* Web Application (User Interface) - React / Javascript / Jquery
* Interface Between Ventilator & Web Application - Raspberry Pi / Flask / Python
* Ventilator control system - Assumed to be arduino but could also be Programmable Logic Controller (PLC). Capability to interface with other systems via USB Serial, SPI, I2C, UART

### Data Transfer Protocols
|Parties | Data Type |
| ------ | ------ |
| Cloud <-> Web Application | HTTPS |
| Web Application <-> Raspberry Pi | HTTPS |
| Raspberry Pi <-> Arduino | Serial |

See [Deployment Options](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/Deployment-Options) for charts & diagrams on different deployments.