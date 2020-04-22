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

### MVP Architecture
![](https://docs.google.com/drawings/d/e/2PACX-1vTt3TrvPFuiYLBcf_J5vSKsRIO9JvXXbBNRcyVZeCBIyCx3j2QEjqTJrVQbIRr5dGhcOq4DRlLSilbw/pub?w=960&h=720)

See [Deployment Options](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/Deployment-Options) additional deployment options.