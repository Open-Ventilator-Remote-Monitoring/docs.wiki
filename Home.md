### Goals
The goal of this project is provide a remote monitoring system for low-cost emergency ventilators that is: Low cost, Lightweight, Quick to deploy, Quickly Scalable, Easy to update, Interoperable with as many ventilators as possible.

### Timeline
| Target Date | Milestone |
| ----- | ----- |
| Fri, 10-Apr-2020 | Bare Bones MVP To Begin Validation Process |

![](https://docs.google.com/drawings/d/e/2PACX-1vSbvisTo9ZDuLB3LjaSoMMXdLp-qMB9lWplGCE9PbOsoex3yD7rOOhGMliPI33L7qiUjeP2Z7tua9eD/pub?w=480&h=360)  
[covid19.healthdata.org/projections](https://covid19.healthdata.org/projections)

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
