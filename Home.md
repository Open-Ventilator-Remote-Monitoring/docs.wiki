### Goals
The goal of this project is provide a remote monitoring system for devices used during Covid-19 crisis. The sytems is design to be secure, reliable, low cost, lightweight, quick to deploy, quickly scalable, easy to update & maintain, and interoperable with as many devices as possible.

### Documentation
* This wiki provides general documentation on requirements, specs, etc
* The individual project repo README docs (e.g. [rails app](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-remote-monitoring), [rapsberry pi app](https://github.com/Open-Ventilator-Remote-Monitoring/remote-ventilator-monitor-pi), [arduino-app](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino))
 contain information only on how to set up a development environment on that platform. 
### Timeline
| Target Date | Milestone | Result |
| ----- | ----- | ---- |
| Weds, 22-Apr-2020 | Begin Testing MVP in Lab | Good feedback from lab with a few improvements |
| 1-May-2020 | Gather clinician feedback and test in device integration lab |  |

### Architecture Overview
![](https://docs.google.com/drawings/d/e/2PACX-1vSQ21mqhgCu-EVvKzug0rxqUnNBenCfdud_fF4higiQOlfnWk2Y4_OS2YQ0iJeB11u33TG9t5s-R7Z1/pub?w=960&h=720)

### Pro's & Cons of this Project
#### Benefits
- Secure HTTPS communication between cloud, dashboard application, and ventilator
- Lightweight - uses minimum compute resources (data is not sent to cloud)
- Minimum hardware requirements for desktop computer and cloud server
- Cloud based architecture means updates can continuously rolled out
- Required hardware (Raspberry Pi) is low cost ($5-55), locally source-able, and available in high volumes

#### Drawbacks
- Does not use medical grade hardware / software
- Security - offers only consumer-grade security
- Reliability - offers only consumer-grade reliability
- Requires network connection - if hospital does not have wifi it may require running an ethernet cable
