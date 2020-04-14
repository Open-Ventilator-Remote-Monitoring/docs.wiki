This starts with Software Requirements Specification (SRS)

| Potential Hazard / Risk | Mitigation Strategy |
| ----- | ----- |
| ** Web browser misses an alarm **|  |
| ** Web browser displays false alarm ** |  |
| If connection to ventilator dies, the dashboard might display old data | Added error handling to the dashboard to alert if the connection dies |
| Serial data might get corrupted between Ventilator and Raspberry Pi | Added checksum |
| Dashboard does not receive accurate updates |  |
| Dashboard does receives corrupted information |  |

* Make a fault tree - need to understand what can go wrong and how we can mitigate it
