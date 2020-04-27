### Clinical Review - scheduled for 1-May-2020
Please add your questions for the clinicians here:
| Question | Clinician Feedback |
| ---- | ---- |
| Is the user interface simple enough? |  |
| Should a mouse & keyboard be included at the dashboard station? |  |
| Should users be given a choice on whether to turn off ventilator display for specific ventilators when there is no patient in the room? If so, who will turn on/off the individual ventilator display? |  |
| How many beds should be shown on one dashboard? |  |
| Which ventilators should be shown on one dashboard? (e.g. those for a Floor, or those in a Unit?) |  |
| Should ventilators with alarms float to the top of the list? Or should the ventilator position remain stationary? |  |
| Should we use a **Row** or **Grid** layout? |  |
| For each individual ventilator panel - do you prefer two columns for each ventilator (i.e. name & alarm statues) or just one column (name only with alarm status indicated by background color? |  |
| Is the font size large enough? |  |
|  |  |


### Functional Tests - performed on 4/22/2020
| Test | Procedure | Pass/Fail Criteria | Results: 4/22/20 |
| ---- | ---- | ---- | ---- |
| Network Connection | Unplug ethernet cable | Verify the dashboard indicates a network error | PASS (Network Error displayed)|
| Soundear Connection | Unplug the 2.5mm cable from the soundear | Verify the dashboard indicates and audio alarm| PASS (Audio alarm displayed) Note: SoundEar display normal |
| Soundear Alarm | Trigger an audio alarm on the soundear | Verify the dashboard indicates and audio alarm | PASS (Audio alarm displayed) Note: After sound stopped the audio alarm properly reset |
|  |  |  | |

### Technical Tests
| Test | Procedure | Pass/Fail Criteria | Results: 4/22/20 |
| ---- | ---- | ---- | ---- |
| Soundear Output Signal | Check soundear voltage output with a multimeter | Soundear outputs 5V or 0V depending on alarm state | MIXED: SoundEar outputs 4.3V when on. Outputs 0.0V when alarm triggered |
| Soundear Output Polarity | Check soundear output polarity with a multimeter | Soundear outputs correct polarity (TBD) | PASSED |
| Soundear-to-Pi Cable output voltage | Unplug the soundear cable from the pi. Measure the cable output voltage with a multimeter | Verify that the cable correctly outputs 3.3v to the pi input pins | MIXED: SoundEar outputs 2.67V when through the resistor setup when on. Outputs 0.0V when alarm triggered |
|  |  |  |

### Security Tests
| Test | Procedure | Pass/Fail Criteria | Results: 4/22/20 |
| ---- | ---- | ---- | ---- |
| Heroku SSL | Try to access the non-secure site, e.g. http://www.ventilatormonitor.com | Verify that requests to the **http** site are redirected to the **https** site and that access to the unsecured http site is not allowed | PASSED: Verified the **https** site was active |
| Pi API Key | Enter the incorrect api key for a pi into www.ventilatormonitor.com and try to access the pi | Verify that the pi does not accept a web request with an invalid api key | |
|  |  |  |

### Improvement Areas from Lab Testing 4/22/2020
| Test Result | Root Cause | Fix | Verification: 4/22/20 |
| ---- | ---- | ---- | ---- |
| Raspberry Pi did not signal alarm when either ground or GPIO 4 wires were removed | Raspberry Pi internal pull-up resistor was pulling input to high | Disabled RPi internal pullup resistor and updated code `commit 4e42398` | PASSED: Verified the fix was applied by pulling out the connector to the RPi which triggered an alarm |
| Security certificates missing after software update - folder moved in code update | No good update / automated testing process to deploy new code | Working to develop a code updating and automated testing process | TBD: Verified the fix worked, but automated testing has still yet to be deployed |
