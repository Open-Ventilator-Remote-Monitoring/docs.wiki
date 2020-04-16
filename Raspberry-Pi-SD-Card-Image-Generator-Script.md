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
Before you begin, make sure you have [openssl](https://www.openssl.org/) installed on your system

### Generate a Root Key (rootCA.key)
1. `openssl genrsa -des3 -out rootCA.key 2048`
2. You will be asked for a password - you will use this password each time you create a new certificate in the future.

### Generate a Root SSL Certificate (rootCA.pem)
1. `openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.pem`
2. When prompted, enter your Country, State, City, Organization & Unit. For the Common Name, enter `Ventilator Monitor Local Certificate`

### Trust the Root Certificate
Perform this step on the computer that will run the web browser (React) app. After you instruct your operating system to trust the root certificate, a web browser running on that OS will automatically trust all raspberry pi certificates which have been signed by that root certificate. These instructions are listed for a mac:
1. In Finder, open `Applications > Utilities > Keychain Access`
2. `File > Import` and select the rootCA.pem root certificate
3. Click the `Certificates` menu
4. Select the root certificate you just uploaded, i.e. `Ventilator Monitor Local Certificate`
5. Select the `Trust` Menu
6. Set the `When using this certificate:` value to `Always Trust`

### Create a security certificate for one raspberry pi
1. Create a `server.csr.cnf` file with the following content:
```
[req]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn

[dn]
C=US
ST=EnterYourState
L=EnterYourCity
O=EnterYourOrganization
OU=EnterYourOrganizationUnit
emailAddress=EnterYourEmailAddress
CN = ventilator-1.local
```
Substitute the appropriate values for State, City, Organization, Unit, and Email.

The Common Name (CN) is **very important** - be sure to the exact device hostname (with a .local extension), as it appears exactly in the raspberry pi's /etc/hostname and /etc/hosts files. This is important because the security certificate we will generate will only be valid for this hostname.






