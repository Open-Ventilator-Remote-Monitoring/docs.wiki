## Soundear Integration - Raspberry Pi

### Requirements - MVP
Our Raspberry Pi app needs to read the soundbuster output (2.5mm jack) on the Soundear 3 audio monitoring device and send that data to the React Dashboard app as as response to an API call from the Dashboard App.

### Overview
The Soundbuster output is normally high (digital 5V). When an alarm is sounded, the Soundbuster output turns low (digital OV). The Soundbuster output on the Soundear 3 can be simulated with an [Arduino Uno running our Soundear Simulator](https://github.com/Open-Ventilator-Remote-Monitoring/soundear-simulator-arduino).

### Warning
* Do not connect the 5V soundbuster/arduino output directly to a raspberry pi! Doing so can damage your pi! The raspberry pi accepcts 3.3v digital input only, so you will need to convert the 5V soundebuster/arduino digital output to 3.3V raspberry pi digital input.
* This guide only covers the concept/development setup. This will need to be ruggedized for production.

### Materials list
* Raspberry Pi
* 2.2k and 3.3k resistors (if using voltage divider option)
* 2.5mm male headphone plug
* Wire leads (with female ends for pi) & solder

### Options for Converting 5V Soundbuster/Arduino Output to 3.3V Raspberry Pi Input
#### Use a simple voltage divider circuit as shown below. 
1. Connect a 3.3k resistor between the raspberry pi's input pin (e.g. GPIO 4) and ground. 
2. Connect a 2.2k resistor between the raspberry pi's input pin and the positive (+) side of the 2.5mm plug
3. Connect the negative (-) side of the 2.5mm plug to the raspberry pi's ground

#### Use a logic level shifter
These haven't been tested but should work. Test thoroughly prior to using:
* https://www.adafruit.com/product/395
* https://www.adafruit.com/product/1875
* https://www.adafruit.com/product/1787

### Schematic
![](https://docs.google.com/drawings/d/e/2PACX-1vQije20yQGw0t3uWS0UM5gQNWn9cNk6MRYR6bJvRvjUgDiohbpgo2_ln_xNOlFhzSh4_MJJBp79Q3y_/pub?w=960&h=720)
For reference: [Raspberry Pi GPIO Pinout](https://www.raspberrypi.org/documentation/usage/gpio/)

### Sample Python Program

```python
# Install gpiozero:
# sudo apt install python3-gpiozero

from gpiozero import Button
from time import sleep

# Need to disable the internal pull-up resistor otherwise this will never trigger
# We can safely do this because the arduino is supplying pull-up voltage
# Note that we can't use GPIO 2 or 3 here because they have built-in physical pull-up resistors
input_from_soundear = Button(4, pull_up = False)

while True:
    # For Debugging: Displays button object
    #print(input_from_soundear)
    if input_from_soundear.is_pressed:
        print("Received: 5V In From Soundear")
    else:
        print("Received: 0V In From Soundear   *** Alarm ***")
    sleep(1)

```