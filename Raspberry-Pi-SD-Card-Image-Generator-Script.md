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

