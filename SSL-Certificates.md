## How to (Manually) Generate Raspberry Pi Security Certificates
### Overview
Each Raspberry Pi needs it's own security certificate which is signed by our Root Certificate. We manually instruct the host computers' operating system to trust this Root Certificate, which in turn allows the web browser to trust any certificate signed by that Root Certificate. Why not just get the individual pi certificates signed by Let's Encrypt? Our pi certificates use internal (.local) hostnames and Let's Encrypt will not sign certificates for internal hostnames.
Before you begin, make sure you have [openssl](https://www.openssl.org/) installed on your system

Currently this process is manual. **TODO:** automate this process in the Raspberry Pi [SD Card Image Generation Script](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/Raspberry-Pi-SD-Card-Image-Generator-Script).

Note: This guide has been adapted from [Daksh Shah's Guide](https://www.freecodecamp.org/news/how-to-get-https-working-on-your-local-development-environment-in-5-minutes-7af615770eec/) and [Miguel Grinberg's Guide](https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https). Big shout-out to them both.

### Generate a Root Key (rootCA.key) - private key
Note: this is your private key - you need to protect this
1. `openssl genrsa -des3 -out rootCA.key 2048`
2. You will be asked for a password - you will use this password each time you create a new certificate in the future.

### Generate a Root SSL Certificate (rootCA.pem) - public key
1. `openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 1024 -out rootCA.pem`
2. When prompted, enter your Country, State, City, Organization & Unit. For the Common Name, enter `Ventilator Monitor Local Certificate`

### Trust the Root Certificate
Perform this step on the computer that will run the web browser (React) app. After you instruct your operating system to trust the root certificate, a web browser running on that OS will automatically trust all raspberry pi certificates which have been signed by that root certificate. These instructions are listed for a mac (view [raspbian instructions instead](https://raspberrypi.stackexchange.com/questions/76419/entrusted-certificates-installation)):
1. In Finder, open `Applications > Utilities > Keychain Access`
2. `File > Import` and select the `rootCA.pem` root certificate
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

The Common Name (`CN`) is **very important** - be sure to the exact raspberry pi hostname (with a .local extension), as it appears exactly in the raspberry pi's /etc/hostname and /etc/hosts files. This is important because the security certificate we will generate will only be valid for this hostname.

2. Create a `v3.ext` file with the following content:
```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = ventilator-1.local
```
Again, for the `DNS.1` value, be sure to enter the exact rapsberry pi hostname.

3. Create certificate key for this rapsberry pi:
```
openssl req -new -sha256 -nodes -out server.csr -newkey rsa:2048 -keyout server.key -config <( cat server.csr.cnf )
```
The key is stored in `server.key`

4. Create a security certificate for this raspberry pi:
```
openssl x509 -req -in server.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out server.crt -days 500 -sha256 -extfile v3.ext
```
The security certificate is stored in server.crt

### Add the new certificate to the raspberry pi
1. Copy the **server.key** and **server.crt** files over to the raspberry pi's flask working directory. For example, to use SCP to copy the server.key from your current directory to the /flaskapp directory on the raspberry pi at, you might use: 
```
scp server.crt pi@ventilator-1.local:/home/pi/flaskapp
```
2. If you haven't already done so, update the start.sh script on the raspberry pi to start the gunicorn web server with the security certificate you just created:
```
gunicorn --certfile server.crt --keyfile server.key --bind ${LISTEN}:${PORT} 'wsgi:create_app()'
```
3. When you start the webserver, be sure to instruct it to listen on port 443 (instead of port 80), e.g.:
```
FLASK_ENV=development FLASK_PORT=443 ./start.sh
```

### Test the security certificate
1. Open a web browser on the same computer that you previously instructed to trust the Root Security Certificate.
2. Make a GET request to the raspberry pi's API secure endpoint, e.g.:
```
https://ventilator-1.local/api/ventilator
```
You should receive a valid JSON response.