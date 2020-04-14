### MGB/Partners Requirements for Deployment
* Need to have encrypted communication between endpoints: rails-to-dashboard and dashboard-to-pi
* Need to maintain Quality of Service (QOS) for alarms
* Need to be able to connect to raspberry pi's via either ethernet or wifi (with encryption)
* Partners needs to maintain ownership & control of the server and all of it's own data, regardless of whether this data is Personally Identifiable Information (PII).
* No part of the application may be publicly accessible from the main internet
* Dashboard needs to talk to pi's which may not be on same subnet/local-area-network

### Additional General Requirements/Goals
* Seek to minimize configuration headaches and maximize portability where possible. Potential solutions include dockerizing code, using a Platform-as-a-Service (Paas) such as [nanobox](https://nanobox.io/) with [vultr](https://www.vultr.com/) or [heroku](https://www.heroku.com/). This will save hospital IT teams the need to maintain the software.

### Option #1 - Obtain SSL Certificates for Each Raspberry Pi
![](https://docs.google.com/drawings/d/e/2PACX-1vSXvw0ErpGFBsKOZSkZQ8YRrTOmLgkKpX_AU-EcN_fl161Hc9JzWbpKGDImnNINgBIpgF3xGhZXLFLT/pub?w=960&h=720)

### Option #2 - Use ZeroTier to Create a Virtual LAN
![](https://docs.google.com/drawings/d/e/2PACX-1vRhONgNrBy_s1yfw71LLSka1Ego2S49Hp9b1u27-MMLWUmf7KctkJ2iHOYURSPyEH1YQ7pvwJLYOE4o/pub?w=960&h=720)

### Options for Deployment
| Nanobox/Vultr/ZeroTier | Heroku/Pi-Security-Certs |
| ----- | ----- |
|  |  |
|  |  |
|  |  |




