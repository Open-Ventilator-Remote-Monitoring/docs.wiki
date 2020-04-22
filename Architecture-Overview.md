### Minimum Viable Product (MVP) Architecture
![](https://docs.google.com/drawings/d/e/2PACX-1vTt3TrvPFuiYLBcf_J5vSKsRIO9JvXXbBNRcyVZeCBIyCx3j2QEjqTJrVQbIRr5dGhcOq4DRlLSilbw/pub?w=960&h=720)

### Stack Layers
* Cloud Server - Ruby on Rails
* Web Application (User Interface) - React / Typescript
* Raspberry Pi - Flask / Python
* Soundear Audio Monitor

### Data Transfer Protocols
|Parties | Data Type |
| ------ | ------ |
| Cloud <-> Web Application | HTTPS |
| Web Application <-> Raspberry Pi | HTTPS |
| Raspberry Pi <-> Soundear Audio Monitor | 5V digital logic |

See [Deployment Options](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/Deployment-Options) additional deployment options.