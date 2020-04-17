### Goals
The goal of this project is provide a remote monitoring system for low-cost emergency ventilators that is: Low cost, Lightweight, Quick to deploy, Quickly Scalable, Easy to update, Interoperable with as many ventilators as possible.

### Documentation
* This wiki provides general documentation on requirements, specs, etc
* The individual project repo README docs (e.g. [rails app](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-remote-monitoring), [rapsberry pi app](https://github.com/Open-Ventilator-Remote-Monitoring/remote-ventilator-monitor-pi), [arduino-app](https://github.com/Open-Ventilator-Remote-Monitoring/ventilator-monitor-arduino))
 contain information only on how to set up a development environment on that platform. 
### Timeline
| Target Date | Milestone |
| ----- | ----- |
| Mon, 20-Apr-2020 | Bare Bones MVP To Begin Testing in Lab |

### Continuous deployment
* Each evening - push updates to nightly branch
* In morning - pull updates from nightly branch

### Pro's & Cons of this Project
#### Benefits
- Rapidly deployable & scalable to thousands of units in 1-2 weeks
- Lightweight - uses minimum compute resources (data is not sent to cloud)
- Minimum hardware requirements for desktop computer and cloud server
- Cloud based architecture means updates can continuously rolled out
- Required hardware (Raspberry Pi) is low cost ($5-60), locally sourceable, and available in high volumes

#### Drawbacks
- Does not use medical grade hardware / software
- Security - offers only consumer-grade security
- Reliability - offers only consumer-grade reliability
- Requires network connection - if hospital does not have wifi it may require running an ethernet cable
