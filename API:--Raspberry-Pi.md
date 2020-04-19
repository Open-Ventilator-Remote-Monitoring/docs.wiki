The Raspberry Pi runs a Python Flask Server which serves as an API endpoint (e.g. ventilator-1.local/api). This API endpoint is called by the Web Browser Javascript application.

### API
* All requests done over HTTPS
* All requests require API Key

#### GET request to Raspberry Pi (connected to soundear):
```
GET /api/v1/status HTTP/1.1
Host: ventilator-1.local
Authorization: OpenVentApiKeyV1 api_key_goes_here
``` 

#### Response from Raspberry Pi to web browser app:

Note: The JSON Schema for this response is [here](https://github.com/Open-Ventilator-Remote-Monitoring/docs/wiki/API-JSON-Schema)

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "device": {
    "id": "xxxxx",
    "currentTime": "2020-04-17T11:58:00Z",
    "roles": {
      "ventilatorAlarmSoundMonitor": true,
      "ventilatorDataMonitor": false
    }
  },
  "ventilatorAlarmSoundMonitor":
  {
    "timestamp": "2020-04-17T11:58:00Z",
    "status": {

    },
    "alerts": {
      "audioAlarm": true
    }
  },
  "ventilatorDataMonitor": {
    "timestamp": "2020-04-17T11:58:00Z",
    "status": {
      "ieRatio": {
        "value": "1/3",
        "uom": "ratio"
      },
      "peakInspiratoryPressure": {
        "value": "79",
        "uom": "CMH2O"
      },
      "peep": {
        "value": "8",
        "uom": "CMH2O"
      },
      "respiratoryRate": {
        "value": "16",
        "uom": "breathsPerMinute"
      },
      "tidalVolume": {
        "value": "635",
        "uom": "ml/kg"
      }
    },
    "alerts": {
    }
  }
}
```

Notes:

* The RP can be in multiple roles. For each role that has a value of true, there should be a key within the object matching the role name.
* The timestamp in the device object is the time the RP is responding to the API. The timestamps in "ventilatorDataMonitor" and "ventilatorAlarmMonitor" are the times when that measurement was captured on the RP. All times shall be represented in ISO-8601 format and shall be in UTC.
* The monitor can raise multiple alerts by having multiple keys with a value of true.

### Authorization

If the Ventilator record in the back-end database has an "api-key" field that is non-empty, the web browser will include the API KEY in every request to the Raspberry Pi. The value of the Authorization header shall be 'OpenVentApiKeyV1' followed by a single space, followed by the api_key (with any leading and trailing white space removed).

Example:  
```
GET /api/ventilator HTTP/1.1
Host: ventilator-1.local
Authorization: OpenVentApiKeyV1 api_key_goes_here
``` 

### Content Type
Unless otherwise stated, the Rapberry Pi's API expects request bodies and issues response bodies as:  
```Content-Type: application-json```

### Cross-origin Requests
The flask server on the raspberry pi is configured to allow CORS requests from the main javascript application

### Ventilator Status - Obsolete **DELETE**
API Call from web browser app to Raspberry Pi:
```
GET /api/ventilator HTTP/1.1
Host: ventilator-1.local
Authorization: OpenVentApiKeyV1 api_key_goes_here
``` 

Response from Raspberry Pi to web browser app:
```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "ventilator": [
    {
      "ieRatio": "1:1", 
      "peakInspiratoryPressure": "79", 
      "peep": "8", 
      "respiratoryRate": "16", 
      "tidalVolume": "635"
    }
  ]
}
```

### Secure Socket Layer (SSL)
TODO: Implement security certificates on the Raspberry Pi's
