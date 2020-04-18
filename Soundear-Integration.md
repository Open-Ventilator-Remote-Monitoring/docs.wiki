## Soundear Integration - Raspberry Pi

### Requirements - MVP
Our Raspberry Pi app needs to read the soundbuster output (2.5mm jack) on the Soundear 3 audio monitoring device and send that data to the React Dashboard app as as response to an API call from the Dashboard App.

### Overview
The Soundbuster output is normally high (digital 5V). When an alarm is sounded, the Soundbuster output turns low (digital OV). The Soundbuster output on the Soundear 3 can be simulated with an [Arduino Uno running our Soundear Simulator](https://github.com/Open-Ventilator-Remote-Monitoring/soundear-simulator-arduino). 

![](https://docs.google.com/drawings/d/e/2PACX-1vQije20yQGw0t3uWS0UM5gQNWn9cNk6MRYR6bJvRvjUgDiohbpgo2_ln_xNOlFhzSh4_MJJBp79Q3y_/pub?w=960&h=720)