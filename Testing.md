### Overview
This page documents the testing procedures to be performed in the lab. This is a work in progress, so please feel free to add content & update the format if necessary

### Functional Tests
| Test | Procedure | Pass/Fail Criteria |
| ---- | ---- | ---- |
| Network Connection | Unplug ethernet cable | Verify the dashboard indicates a network error |
| Soundear Connection | Unplug the 2.5mm cable from the soundear | Verify the dashboard indicates and audio alarm|
| Soundear Alarm | Trigger an audio alarm on the soundear | Verify the dashboard indicates and audio alarm |
|  |  |  |

### Technical Tests
| Test | Procedure | Pass/Fail Criteria |
| ---- | ---- | ---- |
| Soundear Output Signal | Check soundear voltage output with a multimeter | Soundear outputs 5V or 0V depending on alarm state |
| Soundear Output Polarity | Check soundear output polarity with a multimeter | Soundear outputs correct polarity (TBD) |
| Soundear-to-Pi cable output voltage | Unplug the soundear cable from the pi. Measure the cable output voltage with a multimeter | Verify that the cable correctly outputs 3.3v to the pi input pins |
|  |  |  |