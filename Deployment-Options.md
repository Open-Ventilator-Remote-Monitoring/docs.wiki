### MGB/Partners Requirements
* Need to have encrypted communication between endpoints: rails-to-dashboard and dashboard-to-pi
* Need to maintain Quality of Service (QOS) for alarms
* Need to be able to connect to raspberry pi's via either ethernet or wifi (with encryption)
* Partners needs to maintain ownership & control of all of it's data, regardless of whether this data is Personally Identifiable Information (PII).
* No part of the application may be publicly accessible from the main internet

### Additional General Requirements/Goals
* To the best extent possible, create a solution which is portable to many different hospitals. If this is not possible in the short term, first focus on creating a solution for Partners. Later, try to make the solution general to other hospitals.
* Seek to minimize configuration headaches and maximize portability where possible. Potential solutions include dockerizing code, using a Platform-as-a-Service (Paas) such as [nanobox](https://nanobox.io/) with [vultr](https://www.vultr.com/) or [heroku](https://www.heroku.com/). This will save hospital IT teams the need to maintain the software.






