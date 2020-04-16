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
![](https://docs.google.com/drawings/d/e/2PACX-1vSQ21mqhgCu-EVvKzug0rxqUnNBenCfdud_fF4higiQOlfnWk2Y4_OS2YQ0iJeB11u33TG9t5s-R7Z1/pub?w=960&h=720)

See [Deployment Options](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/Deployment-Options) additional deployment options.