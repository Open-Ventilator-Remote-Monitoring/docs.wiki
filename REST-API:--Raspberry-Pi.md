The Raspberry Pi runs a Python Flask Server which serves as an API endpoint (e.g. ventilator-1.local/api). This API endpoint is called by the Web Browser Javascript application.

### Proposed Updated API 17-Apr-2020 - Work in Progress
We need to create a more abstract API which can accommodate both Ventilators and Soundear devices. Here is a proposed spec:

#### GET request to Raspberry Pi (connected to soundear):
```
GET /api/soundear HTTP/1.1
Host: ventilator-1.local
Authorization: OpenVentApiKeyV1 api_key_goes_here
``` 

#### Response from Raspberry Pi to web browser app:
```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "soundear": 
    {
      "soundbusterOutput": "5V", 
    }
}
```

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

### Ventilator Status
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
