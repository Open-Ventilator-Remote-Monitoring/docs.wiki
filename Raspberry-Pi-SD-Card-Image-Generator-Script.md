### Requirements:
We need to create a script to automatically generate a custom Raspberry Pi images for each ventilator. The image will need the following:

### Common to all images:
* Raspbian Lite base image
* Install dependencies (e.g. python dependencies)

### Custom for each image:
* SSL Certificate signed by Root Certificate (.crt & .key)
* API Key
* Custom host name (e.g. ventilator-1.local) - need to come up with good randomized custom ventilator names with minimal chance of collision (e.g. ventilator-sparkling-mountain.local).
* Change default ssh user/password to a custom user/password for that hostname

### Hosting/Running the Script
Our goal is to make it easy for new users to quickly deploy many SD card images (one per raspberry pi). 
Options for hosting this app:
* Shell script
* Desktop app
* Cloud app (possible on heroku server)

## How to Generate Raspberry Pi Security Certificates
### Overview
Each Raspberry Pi needs it's own security certificate which is signed by our Root Certificate. We manually instruct the host computers' operating system to trust this Root Certificate, which in turn allows the web browser to trust any certificate signed by that Root Certificate. Why not just get the individual pi certificates signed by Let's Encrypt? Our pi certificates use internal (.local) hostnames and Let's Encrypt will not sign certificates for internal hostnames.
### Generate a Root Certificate (one time)
Before you begin, make sure you have [openssl](https://www.openssl.org/) installed on your system
1. Generate a RSA-2048 root key (saved to rootCA.key): `openssl genrsa -des3 -out rootCA.key 2048`





