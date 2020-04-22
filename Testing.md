### Overview
This page documents the testing procedures to be performed in the lab. This is a work in progress, so please feel free to add content & update the format if necessary

### Functional Tests
| Test | Procedure | Pass/Fail Criteria | Results: 4/22/20 |
| ---- | ---- | ---- | ---- |
| Network Connection | Unplug ethernet cable | Verify the dashboard indicates a network error | PASS (Network Error displayed)|
| Soundear Connection | Unplug the 2.5mm cable from the soundear | Verify the dashboard indicates and audio alarm| PASS (Audio alarm displayed) Note: SoundEar display normal |
| Soundear Alarm | Trigger an audio alarm on the soundear | Verify the dashboard indicates and audio alarm | PASS (Audio alarm displayed) Note: After sound stopped the audio alarm properly reset |
|  |  |  | |

### Technical Tests
| Test | Procedure | Pass/Fail Criteria |
| ---- | ---- | ---- |
| Soundear Output Signal | Check soundear voltage output with a multimeter | Soundear outputs 5V or 0V depending on alarm state |
| Soundear Output Polarity | Check soundear output polarity with a multimeter | Soundear outputs correct polarity (TBD) |
| Soundear-to-Pi Cable output voltage | Unplug the soundear cable from the pi. Measure the cable output voltage with a multimeter | Verify that the cable correctly outputs 3.3v to the pi input pins |
|  |  |  |

### Security Tests
| Test | Procedure | Pass/Fail Criteria |
| ---- | ---- | ---- |
| Heroku SSL | Try to access the non-secure site, e.g. http://www.ventilatormonitor.com | Verify that requests to the **http** site are redirected to the **https** site and that access to the unsecured http site is not allowed |
| Pi API Key | Enter the incorrect api key for a pi into www.ventilatormonitor.com and try to access the pi | Verify that the pi does not accept a web request with an invalid api key |
|  |  |  |
