This page documents the REST API on each Raspberry Pi.

TODO: Store api keys for each ventilator in the cloud.

## Authorization
TODO: Implement and API Key to include with the HTTP header.

Example:  
```
GET /api/ventilator HTTP/1.1
Host: ventilator-1.local
X-Api-Key: abcdef...
``` 

## Content Type
If not otherwise states, the Rapberry Pi's API expects request bodies and issues response bodies as:  
```Content-Type: application-json```

## Cross-origin Requests
The flask server on the raspberry pi is configured to allow CORS requests from the main javascript application

## 

