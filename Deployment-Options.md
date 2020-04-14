### MGB/Partners Requirements for Deployment
* Encrypted communication between endpoints: rails-to-dashboard and dashboard-to-pi, or create a secure virtual network to secure communication for dashboard-pi
* Connect to raspberry pi's via either ethernet or wifi, which may not be on same subnet/local-area-network
* A separate server provisioned with ability to own all data, authenticate/de-authenticate users, and destroy the server if the FDA Emergency User Authorization (EAU) period ends.
* Data encrypted at rest (e.g. on cloud server) regardless of whether this data is Personally Identifiable Information (PII)
* Maintain Quality of Service (QOS) for alarms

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




