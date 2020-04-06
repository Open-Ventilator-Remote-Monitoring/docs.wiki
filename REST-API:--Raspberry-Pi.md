The Raspberry Pi runs a Python Flask Server which serves as an API endpoint (e.g. ventilator-1.local/api). This API endpoint is called by the Web Browser Javascript application.

### Authorization
TODO: Add API keys

Example:  
```
GET /api/ventilator HTTP/1.1
Host: ventilator-1.local
X-Api-Key: abcdef...
``` 

### Content Type
If not otherwise states, the Rapberry Pi's API expects request bodies and issues response bodies as:  
```Content-Type: application-json```

### Cross-origin Requests
The flask server on the raspberry pi is configured to allow CORS requests from the main javascript application

### Ventilator Status
```POST /api/ventilator```


