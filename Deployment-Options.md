### MGB/Partners Requirements for Deployment
* Need to have encrypted communication between endpoints: rails-to-dashboard and dashboard-to-pi
* Need to maintain Quality of Service (QOS) for alarms
* Need to be able to connect to raspberry pi's via either ethernet or wifi (with encryption)
* Partners needs to maintain ownership & control of the server and all of it's own data, regardless of whether this data is Personally Identifiable Information (PII).
* No part of the application may be publicly accessible from the main internet
* Dashboard needs to talk to pi's which may not be on same subnet/local-area-network

### Additional General Requirements/Goals
* Seek to minimize configuration headaches and maximize portability where possible. Potential solutions include dockerizing code, using a Platform-as-a-Service (Paas) such as [nanobox](https://nanobox.io/) with [vultr](https://www.vultr.com/) or [heroku](https://www.heroku.com/). This will save hospital IT teams the need to maintain the software.

### Options for Deployment
| Nanobox/Vultr/ZeroTier | Heroku/Pi-Security-Certs |
| ----- | ----- |
|  |  |
|  |  |
|  |  |




