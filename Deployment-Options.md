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

### How to Install Zero Tier
Installing ZeroTier is simple, quick and easy!
#### Sign up for a ZeroTier Account
1. Go to my.zerotier.com
2. Sign up for an account
3. Log in
4. Under the `Networks` menu, select `+ Create A Network`
5. Give your network a name

#### Install Zero Tier on the Dashboard Computer
1. Download the ZeroTier Installer for [Windows](https://download.zerotier.com/dist/ZeroTier%20One.msi) or [Mac](https://download.zerotier.com/dist/ZeroTier%20One.pkg) (Reference: [ZeroTier Downloads Page](https://www.zerotier.com/download/)).
2. Check that your install is working by running `sudo zerotier-cli status`. Take note of your network id.
3. Request to join your ZeroTier Network `sudo zerotier-cli join ################`, where `################` is the Network ID of the Network you created previously

#### Install Zero Tier on the Raspberry Pi
1. Install ZeroTier from the command line: `curl -s https://install.zerotier.com | sudo bash`
2. Check that your install is working by running `sudo zerotier-cli status`
3. Request to join your ZeroTier Network `sudo zerotier-cli join ################`

#### Enable Network Access for the Dashboard Computer and Raspberry Pi
1. my.zerotier.com > Networks > Your Network > Members
2. Check the boxes next to the ID's of the Dashboard Computer and Raspberry Pi
3. Take note of the IP addresses for each

#### Test your network connection
1. On each client, run the following: `sudo zerotier-cli listnetworks` You should see your network appear with a status code of 200 (OK)
2. On each client, run `ping <IPADDRESS>` where IPADDRESS is the IP Address of another node on the ZeroTier network as listed on my.zerotier.com. From the dashboard computer, run `ping ventilator-1.local` where ventilator-1.local is the hostname of a ventilator on the network.



